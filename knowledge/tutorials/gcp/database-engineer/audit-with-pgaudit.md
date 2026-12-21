---
description: Turn on pgAudit in Cloud SQL for PostgreSQL, audit every read and write on one table with an auditor role, and find the entries in Cloud Logging.
owner: Claude
status: draft
level: intermediate
topics: [gcp, postgresql, security, monitoring]
last_reviewed:
---

# Audit with pgAudit

Cloud Audit Logs show who changed the **instance**. They don't show who read the `salaries` table. **pgAudit** logs statements inside PostgreSQL, and on Cloud SQL the entries go to Cloud Logging as data access audit logs. In this tutorial you audit one table.

> **Status: draft.** Based on the Google Cloud documentation, checked in December 2026. The steps have not yet been run end to end.

## What you will have at the end

- pgAudit turned on for `learn-pg`
- Every `SELECT`, `INSERT`, `UPDATE`, and `DELETE` on `app.orders` logged
- The audit entry of your own query, with the user who ran it

Allow about 30 minutes.

## Prerequisites

- [Require encrypted connections](require-encrypted-connections.md)
- [Find who changed what](../foundations/find-who-changed-what.md), for data access logs

Audit logs count toward log ingestion: free up to 50 GiB a month per project. Auditing a busy table can create a lot of logs and slow it down a little; audit only what you must.

## Step 1: Turn on the flag

pgAudit needs `cloudsql.enable_pgaudit`, which restarts the instance. Pass all your flags:

```bash
gcloud config configurations activate learn-dev
export DEV_PROJECT=$(gcloud config get-value project)

gcloud sql instances patch learn-pg \
  --database-flags=log_min_duration_statement=500,log_lock_waits=on,max_connections=50,cloudsql.enable_pg_cron=on,cloudsql.iam_authentication=on,cloudsql.enable_pgaudit=on
```

## Step 2: Turn on data access logs for Cloud SQL

pgAudit entries are data access audit logs, which are off by default. Add Cloud SQL to the project's `auditConfigs`, as you did for Cloud Storage in the foundations path:

```bash
gcloud projects get-iam-policy $DEV_PROJECT --format=yaml > policy.yaml
```

Add this to the `auditConfigs` list in `policy.yaml` (create the list if it isn't there):

```yaml
- service: cloudsql.googleapis.com
  auditLogConfigs:
  - logType: ADMIN_READ
  - logType: DATA_READ
  - logType: DATA_WRITE
```

```bash
gcloud projects set-iam-policy $DEV_PROJECT policy.yaml
```

## Step 3: Create the extension and an auditor role

From the VM, connect as `postgres`. The proxy now logs in with IAM, so connect directly to the private IP for this step:

```bash
gcloud compute ssh pg-client --zone=europe-west1-b --tunnel-through-iap
psql "host=db.learn.internal user=postgres dbname=appdb sslmode=require"
```

```sql
CREATE EXTENSION pgaudit;

-- Object auditing: every privilege granted to this role on a table is logged
CREATE ROLE auditor NOLOGIN;
ALTER DATABASE appdb SET pgaudit.role = 'auditor';
GRANT SELECT, INSERT, UPDATE, DELETE ON app.orders TO auditor;
```

The `auditor` role is never used to log in. It is a list: statements on objects it has rights on are audited, whoever runs them. The `ALTER DATABASE` setting applies to new sessions.

## Step 4: Run some queries

Still on the VM, connect as the service account through the proxy:

```bash
psql "host=127.0.0.1 user=pg-client@jdoe-learn-dev-4821.iam dbname=appdb"
```

```sql
SELECT count(*) FROM app.orders;
UPDATE app.orders SET amount = amount + 1 WHERE id = 1;
SELECT 'not audited';
```

## Step 5: Find the entries

On your computer, after a minute:

```bash
gcloud logging read "resource.type=\"cloudsql_database\" \
  AND logName=\"projects/$DEV_PROJECT/logs/cloudaudit.googleapis.com%2Fdata_access\" \
  AND protoPayload.request.@type=\"type.googleapis.com/google.cloud.sql.audit.v1.PgAuditEntry\"" \
  --freshness=30m --limit=5 --format=json
```

Each entry has the database user, the statement class (`READ`, `WRITE`), the object (`app.orders`), and the statement text. `SELECT 'not audited'` is not there: it touched no audited object.

## Step 6: Choose what to audit

| Setting | Audits | Use for |
|---|---|---|
| `pgaudit.role` with grants (this tutorial) | Chosen tables | Sensitive tables |
| `ALTER DATABASE ... SET pgaudit.log = 'write, ddl'` | Statement classes in one database | Schema changes and writes |
| Flag `pgaudit.log` | Statement classes on the whole instance | Rarely; it creates many logs |

Route the entries to a log bucket with a long retention, as in the foundations tutorial [Route logs to a bucket](../foundations/route-logs-to-a-bucket.md). Your sink there already matches them, because its filter catches all audit logs.

## What you learned

- pgAudit logs statements inside PostgreSQL. Cloud SQL sends them to data access audit logs, which you must turn on.
- Object auditing with `pgaudit.role` logs every statement on chosen tables, by any user.
- Audit narrowly: logs cost money and add a little load.

## Exercise

Turn on DDL auditing for `appdb` with `ALTER DATABASE appdb SET pgaudit.log = 'ddl';`. Create and drop a table, and find both statements in the logs.

## Next steps

- Next stage: [Stage 3: Backup, high availability, and disaster recovery](README.md#stage-3-backup-high-availability-and-disaster-recovery)
- All tutorials for this stage: [Stage 2: Access and security](README.md#stage-2-access-and-security)
- Learning path: [Google Cloud for database engineers](../../../../learning-paths/gcp-database-engineer.md#stage-2-access-and-security), stage 2

## Sources

- [Audit a PostgreSQL instance using pgAudit](https://docs.cloud.google.com/sql/docs/postgres/pg-audit)
- [Cloud SQL audit logging](https://docs.cloud.google.com/sql/docs/postgres/audit-logging)
- [pgAudit documentation](https://github.com/pgaudit/pgaudit/blob/main/README.md)
