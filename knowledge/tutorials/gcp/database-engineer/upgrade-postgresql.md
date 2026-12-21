---
description: Upgrade a Cloud SQL for PostgreSQL instance from version 17 to 18 in place, with a precheck, a backup, a downtime probe, and the steps to take afterwards.
owner: Claude
status: draft
level: intermediate
topics: [gcp, postgresql, migration]
last_reviewed:
---

# Upgrade PostgreSQL

Every PostgreSQL major version is supported for five years. Before the end, you must upgrade. Cloud SQL can upgrade **in place** with `pg_upgrade`, which needs downtime. In this tutorial you upgrade a test instance from 17 to 18, the way you would in production.

> **Status: draft.** Based on the Google Cloud documentation, checked in December 2026. The steps have not yet been run end to end.

## What you will have at the end

- A test instance, `learn-pg17`, on PostgreSQL 17, with `pgbench` data
- A precheck that says it is ready, an on-demand backup, and the upgrade to 18
- The downtime, measured with a probe, and the instance deleted

Allow about 45 minutes.

## Prerequisites

- [Set a maintenance window](set-a-maintenance-window.md)

The test instance runs for about 45 minutes, costing a few cents.

`learn-pg` already runs PostgreSQL 18, the newest version that isn't a preview. Never upgrade a production instance to a preview version.

## Step 1: Create a PostgreSQL 17 instance

```bash
gcloud config configurations activate learn-dev
export DEV_PROJECT=$(gcloud config get-value project)

gcloud sql instances create learn-pg17 \
  --database-version=POSTGRES_17 \
  --edition=enterprise \
  --tier=db-g1-small \
  --region=europe-west1 \
  --network=projects/$DEV_PROJECT/global/networks/learn-vpc \
  --no-assign-ip \
  --backup-start-time=02:00 \
  --root-password="$(gcloud secrets versions access latest --secret=pg-postgres-password)"

gcloud sql instances describe learn-pg17 --format="value(ipAddresses[0].ipAddress)"
```

On `pg-client`, add data and an extension, so the upgrade has something to carry. Use the `postgres` password from Secret Manager:

```bash
export PATH=/usr/lib/postgresql/18/bin:$PATH
export PGHOST=PG17_IP PGUSER=postgres PGDATABASE=postgres PGSSLMODE=require
pgbench -i -s 10
psql -c "CREATE EXTENSION pg_stat_statements;"
```

Replace `PG17_IP`.

## Step 2: Plan the upgrade

Write the plan first. It needs:

1. **Compatibility**: read the release notes for the new version. Check extensions, removed settings, and changed behavior.
2. **Test**: upgrade a clone of production first, and run the application's tests against it.
3. **Downtime**: measure it on the clone. It grows with the number of objects, not only data size.
4. **A way back**: there is no downgrade. The way back is the backup taken just before, restored to a new instance.
5. **After**: update extensions, check statistics, and watch performance.

## Step 3: Run the precheck

```bash
gcloud sql instances pre-check-major-version-upgrade learn-pg17 \
  --target-database-version=POSTGRES_18
```

The precheck runs while the instance keeps working. It reports problems, such as an incompatible extension, with how to fix them. Fix everything it reports before you go on.

## Step 4: Take a backup

Cloud SQL takes a backup before and after the upgrade. Take your own too, with a clear name, so you can find it quickly:

```bash
gcloud sql backups create --instance=learn-pg17 --description="Before upgrade to 18"
```

## Step 5: Upgrade, and measure the downtime

On `pg-client`, start the probe from [Test a failover](test-a-failover.md), pointed at `learn-pg17`:

```bash
while true; do
  if psql -tAc "SELECT 1" > /dev/null 2>&1; then echo "$(date -u +%T) ok"; else echo "$(date -u +%T) FAIL"; fi
  sleep 1
done | tee upgrade-probe.log
```

On your computer:

```bash
date -u +%T
gcloud sql instances patch learn-pg17 --database-version=POSTGRES_18
date -u +%T
```

When the probe shows `ok` again, stop it and count the seconds of downtime:

```bash
grep -c FAIL upgrade-probe.log
```

## Step 6: Finish the upgrade

```sql
SELECT version();
SELECT name, default_version, installed_version FROM pg_available_extensions
WHERE installed_version IS NOT NULL;
ALTER EXTENSION pg_stat_statements UPDATE;
SELECT count(*) FROM pg_stats WHERE schemaname = 'public';
```

If `pg_stats` returns 0 for your tables, the planner has no statistics yet; run `ANALYZE;` before the application's load arrives. Watch Query insights for queries whose plans changed.

## Step 7: Clean up

```bash
gcloud sql instances delete learn-pg17 --quiet
```

## What you learned

- In-place upgrades use `pg_upgrade` and need downtime; measure it on a copy first.
- Run the precheck, take a named backup, and have a written way back.
- After the upgrade, update extensions and make sure the planner has statistics.

## Exercise

Write the upgrade plan for `learn-pg` to the next major version, when it leaves preview: the test steps, the expected downtime based on this tutorial, who to tell, and the rollback steps with commands.

## Next steps

- You have finished the database engineer tutorials. Continue with [stage 5 of the learning path](../../../../learning-paths/gcp-database-engineer.md#stage-5-alloydb-and-spanner), AlloyDB and Spanner.
- All tutorials for this stage: [Stage 4: Monitoring, performance, and upgrades](README.md#stage-4-monitoring-performance-and-upgrades)
- Learning path: [Google Cloud for database engineers](../../../../learning-paths/gcp-database-engineer.md#stage-4-monitoring-performance-and-upgrades), stage 4

## Sources

- [Upgrade the database major version in place](https://docs.cloud.google.com/sql/docs/postgres/upgrade-major-db-version-inplace)
- [Database versions and version policies](https://docs.cloud.google.com/sql/docs/postgres/db-versions)
- [PostgreSQL: Versioning policy](https://www.postgresql.org/support/versioning/)
- [PostgreSQL 18 release notes](https://www.postgresql.org/docs/18/release-18.html)
