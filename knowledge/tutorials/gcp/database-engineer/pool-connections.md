---
description: Put PgBouncer in transaction pooling mode in front of Cloud SQL for PostgreSQL, behind the Auth Proxy with IAM login, and serve 200 clients with a small pool of server connections.
owner: Claude
status: draft
level: intermediate
topics: [gcp, postgresql, performance]
last_reviewed:
---

# Pool connections

Every PostgreSQL connection is a process with its own memory. `learn-pg` allows 50. An application with 200 workers, each holding a connection, can't connect, even if most of them are idle. A **connection pooler** shares a few server connections among many clients. In this tutorial you run **PgBouncer** on the client VM.

> **Status: draft.** Based on the Google Cloud documentation and the PgBouncer documentation, checked in December 2026. The steps have not yet been run end to end.

## What you will have at the end

- A `pgbench` run with 200 clients that fails when connecting directly
- PgBouncer on `pg-client`, in transaction mode, in front of the Auth Proxy
- The same run succeeding through PgBouncer, with at most 20 server connections

Allow about 35 minutes.

## Prerequisites

- [Find slow queries](find-slow-queries.md)

PgBouncer is free.

## Step 1: Hit the limit

On `pg-client`:

```bash
gcloud compute ssh pg-client --zone=europe-west1-b --tunnel-through-iap
export PATH=/usr/lib/postgresql/18/bin:$PATH
export PGHOST=127.0.0.1 PGUSER=pg-client@jdoe-learn-dev-4821.iam PGDATABASE=appdb
pgbench -c 200 -T 60 -n -S
```

It fails with `sorry, too many clients already` or `remaining connection slots are reserved`. `max_connections` is 50, from stage 1, and Cloud SQL reserves some slots for itself.

## Step 2: Choose a pooler

| Option | Where it runs | Notes |
|---|---|---|
| **Managed Connection Pooling** | Inside Cloud SQL | Enterprise Plus edition only. Nothing to run. |
| **PgBouncer** on a VM or as a sidecar | Your infrastructure | Any edition. You run and update it. |
| Pool in the application | Each application process | Helps, but 50 processes with a pool of 5 is still 250 connections |

`learn-pg` is Enterprise, so this tutorial uses PgBouncer.

## Step 3: Install and configure PgBouncer

```bash
sudo apt-get install -y pgbouncer
```

PgBouncer connects to the Auth Proxy on port 5432, which logs in with IAM. Write `/etc/pgbouncer/pgbouncer.ini`; replace the project ID:

```bash
sudo tee /etc/pgbouncer/pgbouncer.ini > /dev/null <<'INI'
[databases]
appdb = host=127.0.0.1 port=5432 dbname=appdb user=pg-client@jdoe-learn-dev-4821.iam

[pgbouncer]
listen_addr = 127.0.0.1
listen_port = 6432
auth_type = trust
auth_file = /etc/pgbouncer/userlist.txt
admin_users = pgb_admin
pool_mode = transaction
default_pool_size = 20
max_client_conn = 500
INI

sudo tee /etc/pgbouncer/userlist.txt > /dev/null <<'TXT'
"pg-client@jdoe-learn-dev-4821.iam" ""
"pgb_admin" ""
TXT

sudo systemctl restart pgbouncer
sudo systemctl status pgbouncer --no-pager | head -5
```

- `pool_mode = transaction` gives a server connection to a client only for one transaction. This gets the most out of each connection.
- `default_pool_size = 20` caps the server connections for this database and user.
- `auth_type = trust` with `listen_addr = 127.0.0.1` lets only programs on this VM connect, with no password. That is fine for a single VM in a tutorial. If PgBouncer listens on the network, use `scram-sha-256` and real passwords or `auth_query`.

## Step 4: Run the load through PgBouncer

```bash
pgbench -h 127.0.0.1 -p 6432 -c 200 -T 60 -n -S -P 10
```

All 200 clients run. In another session, look at the pools:

```bash
psql -h 127.0.0.1 -p 6432 -U pgb_admin pgbouncer -c "SHOW POOLS;"
```

`cl_active` and `cl_waiting` count clients; `sv_active` and `sv_idle` count server connections, which never go above 20. On the instance, `SELECT count(*) FROM pg_stat_activity;` agrees.

## Step 5: Know what transaction mode breaks

In transaction mode, a client may get a different server connection for each transaction. Anything that lives in a **session** doesn't work reliably:

- `SET` without `LOCAL`, and temporary tables kept across transactions
- Advisory locks held across transactions
- `LISTEN`
- Prepared statements, unless PgBouncer's `max_prepared_statements` is set (PgBouncer 1.21 and later)

If an application needs these, use `pool_mode = session` for it, which saves less.

## What you learned

- Each PostgreSQL connection costs memory; a pooler shares a few among many clients.
- Managed Connection Pooling needs Enterprise Plus. PgBouncer works with any edition.
- Transaction mode saves the most, and breaks session features.

## Exercise

Run the 200-client test with `default_pool_size = 5`, then `40`. Compare `tps` and latency. Explain why more server connections isn't always faster on a 1-vCPU instance.

## Next steps

- Next tutorial: [Right-size an instance](right-size-an-instance.md)
- All tutorials for this stage: [Stage 4: Monitoring, performance, and upgrades](README.md#stage-4-monitoring-performance-and-upgrades)
- Learning path: [Google Cloud for database engineers](../../../../learning-paths/gcp-database-engineer.md#stage-4-monitoring-performance-and-upgrades), stage 4

## Sources

- [Managed Connection Pooling overview](https://docs.cloud.google.com/sql/docs/postgres/managed-connection-pooling)
- [PgBouncer configuration](https://www.pgbouncer.org/config.html)
- [PgBouncer features and pool modes](https://www.pgbouncer.org/features.html)
