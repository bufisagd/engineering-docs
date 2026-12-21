---
description: Create a Cloud SQL for PostgreSQL read replica, send read queries to it, prove that it refuses writes, and measure replication lag under load.
owner: Claude
status: draft
level: intermediate
topics: [gcp, postgresql, replication]
last_reviewed:
---

# Add a read replica

Reports and dashboards can slow down the database your application writes to. A **read replica** is a copy that follows the primary through PostgreSQL streaming replication and takes read queries. In this tutorial you create one and watch it fall behind under load.

> **Status: draft.** Based on the Google Cloud documentation, checked in December 2026. The steps have not yet been run end to end.

## What you will have at the end

- A replica, `learn-pg-replica`, in `europe-west1`, reachable through a second Auth Proxy
- A write refused by the replica
- Replication lag measured while `pgbench` runs on the primary, then the replica deleted

Allow about 35 minutes.

## Prerequisites

- [Test a failover](test-a-failover.md)

The replica costs the same as the primary while it runs, about 1.70 US dollars a day.

## Step 1: Understand replicas and HA

| | HA standby | Read replica |
|---|---|---|
| Purpose | Survive a zone failure | Spread read load |
| Replication | Synchronous, at the disk | Asynchronous, PostgreSQL streaming |
| Can be read | No | Yes |
| Can lag behind | No | Yes |
| Takes over automatically | Yes | No; you promote it |

## Step 2: Create the replica

```bash
gcloud config configurations activate learn-dev
gcloud sql instances create learn-pg-replica \
  --master-instance-name=learn-pg \
  --region=europe-west1 \
  --tier=db-custom-1-3840 \
  --availability-type=ZONAL

gcloud sql instances describe learn-pg-replica \
  --format="yaml(instanceType,masterInstanceName,ipAddresses,connectionName)"
```

The replica copies the primary's network, flags, users, and data. It needs backups and point-in-time recovery on the primary, which you turned on in stage 1.

## Step 3: Connect to the replica

On `pg-client`, start a second proxy on port 5433 for the replica, with IAM login:

```bash
gcloud compute ssh pg-client --zone=europe-west1-b --tunnel-through-iap
cloud-sql-proxy --private-ip --auto-iam-authn --port=5433 jdoe-learn-dev-4821:europe-west1:learn-pg-replica &
export PGUSER=pg-client@jdoe-learn-dev-4821.iam PGDATABASE=appdb
psql -h 127.0.0.1 -p 5433
```

```sql
SELECT pg_is_in_recovery();
SELECT count(*) FROM app.orders;
INSERT INTO app.orders (amount) VALUES (1);
```

`pg_is_in_recovery()` is `t`. The read works. The insert fails with `cannot execute INSERT in a read-only transaction`.

## Step 4: Measure lag under load

In one SSH session, run a write load on the **primary** (port 5432):

```bash
export PATH=/usr/lib/postgresql/18/bin:$PATH
pgbench -h 127.0.0.1 -p 5432 -c 4 -T 180 -P 10
```

In a second session, check the lag on the **replica** every 5 seconds:

```bash
export PGUSER=pg-client@jdoe-learn-dev-4821.iam PGDATABASE=appdb
for i in $(seq 36); do
  psql -h 127.0.0.1 -p 5433 -tAc "SELECT now() - pg_last_xact_replay_timestamp()"
  sleep 5
done
```

The lag is usually under a second, and may grow while the load runs. In the console, open **Monitoring > Metrics explorer**, and chart **Cloud SQL Database > Replication > Replica lag** for `learn-pg-replica`. You add an alert on it in stage 4.

A replica that lags returns old data. Send it only queries that can accept that, such as reports, not "show me the order I just placed".

## Step 5: Delete the replica

```bash
gcloud sql instances delete learn-pg-replica --quiet
```

Stop the second proxy on the VM with `kill %1`.

## What you learned

- A read replica follows the primary asynchronously, refuses writes, and can lag.
- It inherits the primary's network, flags, and users.
- Measure lag under load, and send only lag-tolerant reads to replicas.

## Exercise

Before deleting the replica, run a long query on it, such as `SELECT pg_sleep(600)` inside a transaction, while `pgbench` runs on the primary. What happens to the lag, and why? Look up `max_standby_streaming_delay` in the Cloud SQL flags list.

## Next steps

- Next tutorial: [Promote a cross-region replica](promote-a-cross-region-replica.md)
- All tutorials for this stage: [Stage 3: Backup, high availability, and disaster recovery](README.md#stage-3-backup-high-availability-and-disaster-recovery)
- Learning path: [Google Cloud for database engineers](../../../../learning-paths/gcp-database-engineer.md#stage-3-backup-high-availability-and-disaster-recovery), stage 3

## Sources

- [About replication in Cloud SQL](https://docs.cloud.google.com/sql/docs/postgres/replication)
- [Create read replicas](https://docs.cloud.google.com/sql/docs/postgres/replication/create-replica)
- [Cloud SQL metrics](https://docs.cloud.google.com/monitoring/api/metrics_gcp_c#gcp-cloudsql)
