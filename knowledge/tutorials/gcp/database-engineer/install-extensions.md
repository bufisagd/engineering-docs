---
description: List the PostgreSQL extensions available on Cloud SQL, install common ones, and turn on extensions such as pg_cron that need a database flag.
owner: Claude
status: draft
level: beginner
topics: [gcp, postgresql, configuration]
last_reviewed:
---

# Install extensions

You can't install files on a Cloud SQL server, so you can only use the extensions Google provides. The list is long, but not unlimited. In this tutorial you find what is available, install a few, and turn on one that needs a flag.

> **Status: draft.** Based on the Google Cloud documentation, checked in December 2026. The steps have not yet been run end to end.

## What you will have at the end

- `pg_stat_statements`, `pgcrypto`, and `vector` installed in `appdb`
- `pg_cron` turned on with a flag, and a job that runs every minute
- A way to check whether an extension you need is available

Allow about 25 minutes.

## Prerequisites

- [Manage users and roles](manage-users-and-roles.md)

No extra cost. Turning on `pg_cron` restarts the instance.

## Step 1: List what is available

```bash
gcloud config configurations activate learn-dev
gcloud sql connect learn-pg --user=postgres --database=appdb
```

```sql
SELECT count(*) FROM pg_available_extensions;
SELECT name, default_version, installed_version
FROM pg_available_extensions
WHERE name IN ('pg_stat_statements', 'pgcrypto', 'vector', 'postgis', 'pg_cron', 'pgaudit', 'timescaledb');
```

`timescaledb` is not in the list: it isn't supported on Cloud SQL. Check the documentation's extension list **before** you move a database that depends on an extension.

## Step 2: Install common extensions

```sql
CREATE EXTENSION IF NOT EXISTS pg_stat_statements;
CREATE EXTENSION IF NOT EXISTS pgcrypto;
CREATE EXTENSION IF NOT EXISTS vector;
\dx
```

`postgres` can do this because `cloudsqlsuperuser` may create extensions that normally need a superuser.

Try each one:

```sql
SELECT query, calls FROM pg_stat_statements ORDER BY calls DESC LIMIT 5;
SELECT encode(digest('hello', 'sha256'), 'hex');
SELECT '[1,2,3]'::vector <-> '[1,2,4]'::vector AS distance;
```

Extensions are installed per database. Install them in each database that needs them.

## Step 3: Turn on an extension that needs a flag

Some extensions need a flag first, because they load a library when PostgreSQL starts. `pg_cron` needs `cloudsql.enable_pg_cron`. Remember to pass all your flags:

```bash
gcloud sql instances patch learn-pg \
  --database-flags=log_min_duration_statement=500,log_lock_waits=on,max_connections=50,cloudsql.enable_pg_cron=on
```

The instance restarts. `pg_cron` runs jobs from the `postgres` database by default. Connect there:

```bash
gcloud sql connect learn-pg --user=postgres --database=postgres
```

```sql
CREATE EXTENSION pg_cron;
SELECT cron.schedule_in_database('heartbeat', '* * * * *',
  $$INSERT INTO app.orders (amount) VALUES (0)$$, 'appdb');
```

Wait two minutes, then check:

```sql
SELECT jobname, status, start_time FROM cron.job_run_details ORDER BY start_time DESC LIMIT 3;
SELECT cron.unschedule('heartbeat');
```

## Step 4: Upgrade an extension

Cloud SQL updates the extension files during maintenance, but not the installed version in your database. Check and upgrade:

```sql
\c appdb
SELECT name, default_version, installed_version FROM pg_available_extensions
WHERE installed_version IS NOT NULL AND installed_version <> default_version;
-- For each one:
-- ALTER EXTENSION name UPDATE;
```

## What you learned

- Only the extensions Google provides can be installed. Check the list before a migration.
- `cloudsqlsuperuser` can create extensions; each database needs its own.
- Extensions that load at startup, such as `pg_cron` and `pgaudit`, need a flag and a restart.

## Exercise

Install `postgis` in `appdb`, create a table with a `geography(Point)` column, and find the distance in kilometers between two cities. Then drop the extension again with `DROP EXTENSION postgis CASCADE`.

## Next steps

- Next stage: [Stage 2: Access and security](README.md#stage-2-access-and-security)
- All tutorials for this stage: [Stage 1: Your first managed database](README.md#stage-1-your-first-managed-database)
- Learning path: [Google Cloud for database engineers](../../../../learning-paths/gcp-database-engineer.md#stage-1-your-first-managed-database), stage 1

## Sources

- [Configure PostgreSQL extensions](https://docs.cloud.google.com/sql/docs/postgres/extensions)
- [Configure database flags](https://docs.cloud.google.com/sql/docs/postgres/flags)
- [pg_cron documentation](https://github.com/citusdata/pg_cron)
