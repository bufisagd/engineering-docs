---
description: Drop a table in Cloud SQL for PostgreSQL on purpose, then recover it with point-in-time recovery by cloning the instance to the moment before the mistake and copying the table back.
owner: Claude
status: draft
level: intermediate
topics: [gcp, postgresql, high-availability]
last_reviewed:
---

# Recover with point-in-time recovery

Someone runs `DROP TABLE` on production at 14:03. The last backup is from 02:00. **Point-in-time recovery** (PITR) replays the write-ahead log (WAL) up to 14:02:59. On Cloud SQL, PITR always creates a **new** instance, a clone. In this tutorial you make the mistake and fix it.

> **Status: draft.** Based on the Google Cloud documentation, checked in December 2026. The steps have not yet been run end to end.

## What you will have at the end

- A table, `app.important`, dropped on purpose, and recovered with all its rows
- A clone, `learn-pg-pitr`, made at the moment before the drop, then deleted
- The time the recovery took, from mistake to fixed

Allow about 40 minutes.

## Prerequisites

- [Back up and restore](back-up-and-restore.md)

The clone is a full instance and runs for about half an hour.

## Step 1: Check how far back you can go

```bash
gcloud config configurations activate learn-dev
gcloud sql instances describe learn-pg \
  --format="yaml(settings.backupConfiguration.pointInTimeRecoveryEnabled,settings.backupConfiguration.transactionLogRetentionDays)"
```

The Enterprise edition keeps up to 7 days of logs; Enterprise Plus up to 35. You can recover to any moment in that window.

## Step 2: Create data, and make the mistake

From `pg-client`, connect as `postgres` to the private IP:

```sql
CREATE TABLE app.important AS
  SELECT g AS id, md5(g::text) AS payload FROM generate_series(1, 10000) g;
SELECT count(*) FROM app.important;

SELECT now() AT TIME ZONE 'UTC' AS just_before_the_mistake;
```

Write down the time. Wait a few seconds, then:

```sql
DROP TABLE app.important;
```

In real life, you won't have the exact time. Look for the statement in the PostgreSQL log, or in the pgAudit entries from stage 2, and pick a time just before it.

## Step 3: Clone to the moment before

```bash
date -u +%T
gcloud sql instances clone learn-pg learn-pg-pitr \
  --point-in-time="2026-12-18T10:15:30Z"
date -u +%T
```

Replace the time with the one you wrote down, in UTC, in RFC 3339 format. The clone gets the same settings as `learn-pg`, including its private network.

## Step 4: Check the clone

```bash
gcloud sql instances describe learn-pg-pitr --format="value(ipAddresses[0].ipAddress)"
```

From `pg-client`, connect to the clone:

```sql
SELECT count(*) FROM app.important;
```

10,000 rows. The table is back, in the clone.

## Step 5: Copy the table back

Don't switch the application to the clone: everything written to `learn-pg` after the mistake would be lost. Copy only what was lost. On `pg-client`:

```bash
pg_dump "host=CLONE_IP user=postgres dbname=appdb sslmode=require" \
  --table=app.important --format=custom --file=important.dump

pg_restore --dbname="host=db.learn.internal user=postgres dbname=appdb sslmode=require" \
  --no-owner important.dump
```

Replace `CLONE_IP`. Check on `learn-pg`:

```sql
SELECT count(*) FROM app.important;
```

Write down the total time, from the `DROP` to this check. That is your real recovery time for this kind of mistake.

## Step 6: Clean up

The clone copied the deletion protection setting. Turn it off and delete the clone:

```bash
gcloud sql instances patch learn-pg-pitr --no-deletion-protection
gcloud sql instances delete learn-pg-pitr --quiet
```

## Why high availability doesn't help here

A standby (the next tutorial) receives every change, including `DROP TABLE`, within milliseconds. High availability protects against a failed server or zone. Backups and PITR protect against mistakes. You need both.

## What you learned

- PITR on Cloud SQL creates a new instance, at a moment you choose within the log retention window.
- Copy the lost data back; don't switch to the clone.
- Measure the whole recovery, from mistake to fixed, not only the clone.

## Exercise

Repeat the recovery for an `UPDATE` without a `WHERE` clause, which changed every row of a table. How do you copy back only the old values, without losing rows inserted after the mistake?

## Next steps

- Next tutorial: [Test a failover](test-a-failover.md)
- All tutorials for this stage: [Stage 3: Backup, high availability, and disaster recovery](README.md#stage-3-backup-high-availability-and-disaster-recovery)
- Learning path: [Google Cloud for database engineers](../../../../learning-paths/gcp-database-engineer.md#stage-3-backup-high-availability-and-disaster-recovery), stage 3

## Sources

- [Use point-in-time recovery](https://docs.cloud.google.com/sql/docs/postgres/backup-recovery/pitr)
- [Configure point-in-time recovery](https://docs.cloud.google.com/sql/docs/postgres/backup-recovery/configure-pitr)
- [Clone instances](https://docs.cloud.google.com/sql/docs/postgres/clone-instance)
