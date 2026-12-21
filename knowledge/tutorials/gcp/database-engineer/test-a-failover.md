---
description: Turn on high availability for a Cloud SQL for PostgreSQL instance, run pgbench and a connection probe, trigger a failover, and measure how long the application was down.
owner: Claude
status: draft
level: intermediate
topics: [gcp, postgresql, high-availability]
last_reviewed:
---

# Test a failover

With **high availability** (HA), Cloud SQL keeps a standby in a second zone. If the primary's zone fails, the standby takes over, with the same IP address. In this tutorial you turn it on, fail over on purpose while a load test runs, and measure what the application notices.

> **Status: draft.** Based on the Google Cloud documentation, checked in December 2026. The steps have not yet been run end to end.

## What you will have at the end

- `learn-pg` on a dedicated-core machine type
- A failover, triggered by you, with `pgbench` running
- A log that shows, second by second, when connections failed and when they came back

Allow about 40 minutes.

## Prerequisites

- [Recover with point-in-time recovery](recover-with-pitr.md)

HA doubles the instance cost while it is on: about 3.50 US dollars a day for `db-custom-1-3840`. You turn it off at the end. The dedicated-core type costs about 1.70 US dollars a day without HA, and stage 4 keeps it.

## Step 1: Understand how HA works

- The primary and the standby are in two zones of one region.
- Every write to the primary's disk is also written to the standby's disk, **synchronously**. A committed transaction is never lost in a failover.
- If the primary stops answering, Cloud SQL moves the IP address to the standby. Connections drop, and clients reconnect to the same address.
- The standby can't be read from. For reads, use a replica (the next tutorial).

The Enterprise edition SLA is 99.95%; a failover usually takes about 60 seconds.

## Step 2: Change the machine type and turn on HA

Shared-core types are for testing only. Move to a dedicated core and turn on HA in one change, which restarts the instance:

```bash
gcloud config configurations activate learn-dev
gcloud sql instances patch learn-pg \
  --tier=db-custom-1-3840 \
  --availability-type=REGIONAL

gcloud sql instances describe learn-pg \
  --format="yaml(settings.tier,settings.availabilityType,gceZone,secondaryGceZone)"
```

Write down `gceZone` (the primary) and `secondaryGceZone` (the standby).

## Step 3: Prepare pgbench

On `pg-client`, install `pgbench`. In the PostgreSQL packages it comes with the server package; turn off the local server you don't need:

```bash
gcloud compute ssh pg-client --zone=europe-west1-b --tunnel-through-iap
sudo apt-get install -y postgresql-18
sudo systemctl disable --now postgresql
export PATH=/usr/lib/postgresql/18/bin:$PATH
pgbench --version
```

`pgbench` needs to create tables. Give the service account its own schema. Connect once as `postgres` to the private IP:

```sql
CREATE SCHEMA bench AUTHORIZATION "pg-client@jdoe-learn-dev-4821.iam";
ALTER ROLE "pg-client@jdoe-learn-dev-4821.iam" SET search_path = bench;
```

Then fill the tables, through the proxy, with IAM login:

```bash
export PGHOST=127.0.0.1 PGUSER=pg-client@jdoe-learn-dev-4821.iam PGDATABASE=appdb
pgbench -i -s 10
```

Replace the project ID. Scale 10 makes about 1 million rows.

## Step 4: Start a probe and the load

Open a second SSH session to `pg-client`. In it, start a probe that tries a query every second:

```bash
export PGHOST=127.0.0.1 PGUSER=pg-client@jdoe-learn-dev-4821.iam PGDATABASE=appdb
while true; do
  if psql -tAc "SELECT 1" > /dev/null 2>&1; then echo "$(date -u +%T) ok"; else echo "$(date -u +%T) FAIL"; fi
  sleep 1
done | tee probe.log
```

In the first session, start a five-minute load test, with a progress line every 5 seconds:

```bash
pgbench -c 4 -T 300 -P 5
```

## Step 5: Fail over

On your own computer, while both run:

```bash
date -u +%T
gcloud sql instances failover learn-pg
```

Watch the two sessions:

- `pgbench` prints errors and stops, because its connections were closed. `pgbench` doesn't reconnect, but your application should.
- The probe prints `FAIL` for a while, then `ok` again.

When the probe is back, stop it with Ctrl+C and count:

```bash
grep -c FAIL probe.log
grep FAIL probe.log | sed -n '1p;$p'
```

The number of `FAIL` lines is about the number of seconds the database was unreachable.

## Step 6: Check what changed

```bash
gcloud sql instances describe learn-pg --format="yaml(gceZone,secondaryGceZone,ipAddresses)"
```

The zones have swapped. The IP address is the same, so no client settings changed. Check that no committed data was lost:

```sql
SELECT count(*) FROM bench.pgbench_history;
```

The count only grows; nothing committed before the failover is missing.

## Step 7: Turn HA off

```bash
gcloud sql instances patch learn-pg --availability-type=ZONAL
```

Keep the `db-custom-1-3840` type for stage 4.

## What you learned

- HA keeps a synchronous standby in a second zone, and moves the IP address to it on failover.
- Committed transactions survive a failover; open connections don't. Applications must reconnect.
- Measure a failover with a probe, not only with the console's status.

## Exercise

Write the retry logic an application needs to survive a failover: how many times to retry, how long to wait between tries, and which errors mean "try again". Then run `pgbench` with `--max-tries=10` and a failover again. Does it survive?

## Next steps

- Next tutorial: [Add a read replica](add-a-read-replica.md)
- All tutorials for this stage: [Stage 3: Backup, high availability, and disaster recovery](README.md#stage-3-backup-high-availability-and-disaster-recovery)
- Learning path: [Google Cloud for database engineers](../../../../learning-paths/gcp-database-engineer.md#stage-3-backup-high-availability-and-disaster-recovery), stage 3

## Sources

- [About high availability](https://docs.cloud.google.com/sql/docs/postgres/high-availability)
- [Enable and disable high availability](https://docs.cloud.google.com/sql/docs/postgres/configure-ha)
- [PostgreSQL: pgbench](https://www.postgresql.org/docs/current/pgbench.html)
