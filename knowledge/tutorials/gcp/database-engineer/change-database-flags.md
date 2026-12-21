---
description: Change PostgreSQL settings on Cloud SQL with database flags instead of postgresql.conf, and learn which flags restart the instance.
owner: Claude
status: draft
level: beginner
topics: [gcp, postgresql, configuration]
last_reviewed:
---

# Change database flags

On your own server you edit `postgresql.conf`. On Cloud SQL you can't reach that file. You set **database flags** instead. In this tutorial you change settings, and learn the one mistake everyone makes with flags.

> **Status: draft.** Based on the Google Cloud documentation, checked in December 2026. The steps have not yet been run end to end.

## What you will have at the end

- `log_min_duration_statement` set to 500 ms, without a restart
- `max_connections` changed, with a restart
- An understanding of why every patch must list all flags

Allow about 25 minutes.

## Prerequisites

- [Create a Cloud SQL instance](create-a-cloud-sql-instance.md)

Flags are free.

## Step 1: See the current settings

```bash
gcloud config configurations activate learn-dev
gcloud sql instances describe learn-pg --format="yaml(settings.databaseFlags)"
```

Nothing is listed: no flags are set, so PostgreSQL uses Cloud SQL's defaults. Check a few from `psql`:

```bash
gcloud sql connect learn-pg --user=postgres
```

```sql
SELECT name, setting, unit, context
FROM pg_settings
WHERE name IN ('log_min_duration_statement', 'max_connections', 'shared_buffers', 'work_mem');
```

The `context` column tells you what a change needs. `postmaster` means a restart; `user` or `superuser` usually not.

## Step 2: Set a flag that needs no restart

```bash
gcloud sql instances patch learn-pg --database-flags=log_min_duration_statement=500
```

Queries that take longer than 500 ms are now written to the PostgreSQL log, which goes to Cloud Logging. Check it in `psql`:

```sql
SHOW log_min_duration_statement;
SELECT pg_sleep(1);
```

Then find the entry:

```bash
gcloud logging read 'resource.type="cloudsql_database" AND textPayload:"duration"' \
  --freshness=10m --limit=3 --format="value(textPayload)"
```

## Step 3: Make the common mistake

Set another flag:

```bash
gcloud sql instances patch learn-pg --database-flags=log_lock_waits=on
gcloud sql instances describe learn-pg --format="yaml(settings.databaseFlags)"
```

Only `log_lock_waits` is listed. **`--database-flags` replaces all flags.** `log_min_duration_statement` is gone. Always pass the full list:

```bash
gcloud sql instances patch learn-pg \
  --database-flags=log_min_duration_statement=500,log_lock_waits=on
```

To remove all flags, use `--clear-database-flags`. In Terraform, flags are a list in the instance resource, which avoids this mistake.

## Step 4: Set a flag that restarts the instance

`max_connections` has the `postmaster` context:

```bash
gcloud sql instances patch learn-pg \
  --database-flags=log_min_duration_statement=500,log_lock_waits=on,max_connections=50
```

`gcloud` warns that the instance will restart. Answer `y`. The instance is unavailable for a short time. In production, change such flags in a maintenance window.

## Step 5: Know what you can't change

Not every PostgreSQL setting is a flag. Try:

```bash
gcloud sql instances patch learn-pg --database-flags=data_directory=/tmp
```

The command fails: the flag isn't supported. The documentation lists every supported flag, its allowed values, and whether it restarts the instance. Some flags are Cloud SQL's own, such as `cloudsql.enable_pg_cron`, which you use in tutorial 4.

## Step 6: Set a flag for one database or user

Some settings can also be set the PostgreSQL way, for one role or database, without a flag:

```sql
ALTER DATABASE appdb SET work_mem = '16MB';
ALTER ROLE postgres SET statement_timeout = '30s';
```

These are stored in the database, not in the instance settings. Note them in your documentation, because they don't show in `gcloud sql instances describe`.

## What you learned

- Database flags replace `postgresql.conf`. Only supported flags can be set.
- `--database-flags` replaces the whole list. Always pass every flag.
- Flags with the `postmaster` context restart the instance.

## Exercise

Turn on `log_connections` and `log_disconnections` without losing the other flags. Connect and disconnect once, and find both entries in Cloud Logging.

## Next steps

- Next tutorial: [Manage users and roles](manage-users-and-roles.md)
- All tutorials for this stage: [Stage 1: Your first managed database](README.md#stage-1-your-first-managed-database)
- Learning path: [Google Cloud for database engineers](../../../../learning-paths/gcp-database-engineer.md#stage-1-your-first-managed-database), stage 1

## Sources

- [Configure database flags](https://docs.cloud.google.com/sql/docs/postgres/flags)
- [gcloud sql instances patch](https://docs.cloud.google.com/sdk/gcloud/reference/sql/instances/patch)
- [PostgreSQL: pg_settings](https://www.postgresql.org/docs/current/view-pg-settings.html)
