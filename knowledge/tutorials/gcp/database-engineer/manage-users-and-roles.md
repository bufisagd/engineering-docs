---
description: Create Cloud SQL for PostgreSQL users with gcloud and SQL, see what the cloudsqlsuperuser role can't do, and build least-privilege roles for an application.
owner: Claude
status: draft
level: beginner
topics: [gcp, postgresql, security]
last_reviewed:
---

# Manage users and roles

On Cloud SQL, no one is a real superuser, not even `postgres`. In this tutorial you find out what that means, create users two ways, and build the usual set of application roles: an owner, a writer, and a reader.

> **Status: draft.** Based on the Google Cloud documentation, checked in December 2026. The steps have not yet been run end to end.

## What you will have at the end

- A user created with `gcloud`, and one created with SQL, and the difference between them
- Three roles in `appdb`: `app_owner`, `app_writer`, and `app_reader`
- A list of superuser tasks that fail on Cloud SQL, and what to do instead

Allow about 30 minutes.

## Prerequisites

- [Change database flags](change-database-flags.md)

No extra cost.

## Step 1: Look at the postgres user

```bash
gcloud config configurations activate learn-dev
gcloud sql connect learn-pg --user=postgres --database=appdb
```

```sql
\du
SELECT rolname, rolsuper, rolcreaterole, rolcreatedb, rolreplication
FROM pg_roles WHERE rolname IN ('postgres', 'cloudsqlsuperuser');
```

`postgres` is a member of `cloudsqlsuperuser`, with `CREATEROLE` and `CREATEDB`, but **not** `SUPERUSER` or `REPLICATION`.

## Step 2: Try superuser tasks

Run each line and note the error:

```sql
ALTER ROLE postgres SUPERUSER;
SHOW hba_file;
SELECT pg_read_file('postgresql.conf');
COPY (SELECT 1) TO '/tmp/out.csv';
```

All four fail. What you do instead:

| On your own server | On Cloud SQL |
|---|---|
| Edit `pg_hba.conf` | Control network access (stage 2) and use IAM or passwords |
| Edit `postgresql.conf` | Database flags |
| `COPY ... TO` a server file | `\copy` in `psql`, or `gcloud sql export csv` to a bucket |
| Become superuser | Use `cloudsqlsuperuser`, which can create extensions, event triggers, publications, and replication users |

## Step 3: Create a user with gcloud

```bash
printf '%s' "$(openssl rand -base64 18)" | gcloud secrets create pg-admin-jdoe-password \
  --replication-policy=user-managed --locations=europe-west1 --data-file=-

gcloud sql users create admin_jdoe --instance=learn-pg \
  --password="$(gcloud secrets versions access latest --secret=pg-admin-jdoe-password)"
gcloud sql users list --instance=learn-pg
```

Users created through Cloud SQL (with `gcloud`, the console, or the API) join `cloudsqlsuperuser`. Use this for administrators only.

## Step 4: Create application roles with SQL

Users created with SQL get only what you grant. Back in `psql`, as `postgres`, in `appdb`:

```sql
-- A role that owns the schema and its tables. No one logs in as it.
CREATE ROLE app_owner NOLOGIN;
CREATE SCHEMA app AUTHORIZATION app_owner;

-- Group roles for reading and writing
CREATE ROLE app_reader NOLOGIN;
CREATE ROLE app_writer NOLOGIN;
GRANT USAGE ON SCHEMA app TO app_reader, app_writer;

-- Tables that app_owner creates later get the right grants
ALTER DEFAULT PRIVILEGES FOR ROLE app_owner IN SCHEMA app
  GRANT SELECT ON TABLES TO app_reader;
ALTER DEFAULT PRIVILEGES FOR ROLE app_owner IN SCHEMA app
  GRANT SELECT, INSERT, UPDATE, DELETE ON TABLES TO app_writer;
ALTER DEFAULT PRIVILEGES FOR ROLE app_owner IN SCHEMA app
  GRANT USAGE ON SEQUENCES TO app_writer;

-- Stop everyone from creating objects in the public schema
REVOKE CREATE ON SCHEMA public FROM PUBLIC;
```

`postgres` can create these roles because it has `CREATEROLE`.

## Step 5: Create login users and test them

```sql
CREATE ROLE app_service LOGIN PASSWORD 'change-me-1' IN ROLE app_writer;
CREATE ROLE report_user LOGIN PASSWORD 'change-me-2' IN ROLE app_reader;

GRANT app_owner TO postgres;
SET ROLE app_owner;
CREATE TABLE app.orders (id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY, amount numeric NOT NULL);
RESET ROLE;
```

These passwords are only for this test. In stage 2, you replace passwords with IAM login.

Test as the reader:

```sql
SET ROLE report_user;
SELECT * FROM app.orders;
INSERT INTO app.orders (amount) VALUES (10);
RESET ROLE;
```

The `SELECT` works; the `INSERT` fails with `permission denied`. Do the same as `app_service`: both work.

## Step 6: Clean up the test users

```sql
DROP ROLE report_user;
DROP ROLE app_service;
```

Keep the group roles and the schema; stage 2 uses them.

## What you learned

- No user is a superuser on Cloud SQL. `cloudsqlsuperuser` has a limited set of extra rights.
- Users created through Cloud SQL join `cloudsqlsuperuser`. Users created with SQL get only what you grant.
- Use group roles and default privileges, and give login users membership in a group.

## Exercise

Create a role `app_migrator` that can create and change tables in the `app` schema, but can't read or change data in other schemas. Test it by creating a table as that role.

## Next steps

- Next tutorial: [Install extensions](install-extensions.md)
- All tutorials for this stage: [Stage 1: Your first managed database](README.md#stage-1-your-first-managed-database)
- Learning path: [Google Cloud for database engineers](../../../../learning-paths/gcp-database-engineer.md#stage-1-your-first-managed-database), stage 1

## Sources

- [About PostgreSQL users](https://docs.cloud.google.com/sql/docs/postgres/users)
- [Create and manage users](https://docs.cloud.google.com/sql/docs/postgres/create-manage-users)
- [PostgreSQL: Default privileges](https://www.postgresql.org/docs/current/sql-alterdefaultprivileges.html)
