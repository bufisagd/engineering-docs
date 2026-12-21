---
description: Create a Cloud SQL for PostgreSQL replica in a second region, promote it to a standalone primary as you would after a regional outage, and point clients at it.
owner: Claude
status: draft
level: intermediate
topics: [gcp, postgresql, high-availability, replication]
last_reviewed:
---

# Promote a cross-region replica

HA protects you from losing a zone. To survive losing a whole **region**, keep a replica in another one. If the region fails, you **promote** the replica: it stops following the old primary and starts taking writes. In this tutorial you do that, and point your clients at the new primary.

> **Status: draft.** Based on the Google Cloud documentation, checked in December 2026. The steps have not yet been run end to end.

## What you will have at the end

- A replica, `learn-pg-dr`, in `europe-west4`
- That replica promoted to a standalone instance, taking writes
- The DNS name `db.learn.internal` moved to it, and back
- The promotion time and a list of what a real disaster recovery needs

Allow about 40 minutes.

## Prerequisites

- [Add a read replica](add-a-read-replica.md)

The replica costs about 1.70 US dollars a day, plus traffic between regions.

## Step 1: Create the cross-region replica

```bash
gcloud config configurations activate learn-dev
gcloud sql instances create learn-pg-dr \
  --master-instance-name=learn-pg \
  --region=europe-west4 \
  --tier=db-custom-1-3840 \
  --availability-type=ZONAL

DR_IP=$(gcloud sql instances describe learn-pg-dr --format="value(ipAddresses[0].ipAddress)")
echo $DR_IP
```

The replica gets a private IP from the same range, `10.100.0.0/16`, because a VPC network spans all regions. `pg-client` in `europe-west1` can reach it.

## Step 2: Check that it follows the primary

On `pg-client`, connect directly as `postgres` to `DR_IP` and to the primary, and compare:

```sql
-- On the primary (db.learn.internal)
INSERT INTO app.orders (amount) VALUES (777);

-- On the replica (DR_IP), a moment later
SELECT max(id), pg_is_in_recovery() FROM app.orders;
```

The new row is there, and the replica is in recovery.

## Step 3: Promote it

Imagine `europe-west1` has failed. Promote the replica:

```bash
date -u +%T
gcloud sql instances promote-replica learn-pg-dr
date -u +%T
```

Write down how long it took. Check on the replica:

```sql
SELECT pg_is_in_recovery();
INSERT INTO app.orders (amount) VALUES (888);
```

Recovery is `f`, and the insert works. `learn-pg-dr` is now a standalone instance. It doesn't follow `learn-pg` any more, and that can't be undone.

## Step 4: Point clients at the new primary

Applications use the name `db.learn.internal`. Move it:

```bash
gcloud dns record-sets update db.learn.internal. \
  --zone=learn-internal --type=A --ttl=300 --rrdatas=$DR_IP
```

Clients pick up the new address when their cached answer expires, after up to 300 seconds. A lower TTL, such as 30 seconds, makes this faster in a real setup.

## Step 5: Understand the dangers

In this test, the old primary is still running. Both instances now accept writes, and they have different data: a **split brain**. In a real outage, you must make sure the old primary can't take writes before clients move, for example by stopping it when its region comes back.

Also:

- Asynchronous replication means the replica may miss the last writes before the outage. That loss is your **RPO** (recovery point objective).
- The promoted instance has no replicas and no HA. Add them.
- Applications that use the connection name or IP address directly need changes; DNS names help.

The Enterprise Plus edition offers **advanced disaster recovery**: a designated DR replica, a planned **switchover** that keeps replication in place, and a write endpoint that follows the primary. Read about it before you design DR for production.

## Step 6: Clean up

Point the name back at `learn-pg`, and delete the promoted instance:

```bash
PG_IP=$(gcloud sql instances describe learn-pg --format="value(ipAddresses[0].ipAddress)")
gcloud dns record-sets update db.learn.internal. \
  --zone=learn-internal --type=A --ttl=300 --rrdatas=$PG_IP
gcloud sql instances delete learn-pg-dr --quiet
gcloud sql instances list
```

Only `learn-pg` is left.

## What you learned

- A cross-region replica lets you survive the loss of a region, by promoting it.
- Promotion is one way: the replica becomes a separate instance.
- Real DR needs a plan for split brain, lost writes, DNS, and rebuilding HA and replicas.

## Exercise

Write a one-page DR runbook for `learn-pg`: who decides to fail over, the commands in order, how to check each step, how long each took in this tutorial, and how to fail back when the first region returns.

## Next steps

- Next stage: [Stage 4: Monitoring, performance, and upgrades](README.md#stage-4-monitoring-performance-and-upgrades)
- All tutorials for this stage: [Stage 3: Backup, high availability, and disaster recovery](README.md#stage-3-backup-high-availability-and-disaster-recovery)
- Learning path: [Google Cloud for database engineers](../../../../learning-paths/gcp-database-engineer.md#stage-3-backup-high-availability-and-disaster-recovery), stage 3

## Sources

- [About disaster recovery in Cloud SQL](https://docs.cloud.google.com/sql/docs/postgres/intro-to-cloud-sql-disaster-recovery)
- [Promote replicas](https://docs.cloud.google.com/sql/docs/postgres/replication/manage-replicas#promote-replica)
- [Advanced disaster recovery](https://docs.cloud.google.com/sql/docs/postgres/use-advanced-disaster-recovery)
