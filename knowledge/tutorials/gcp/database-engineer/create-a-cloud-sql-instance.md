---
description: Create a small Cloud SQL for PostgreSQL instance in the Enterprise edition, connect to it with psql, and compare what Google manages with what stays your job.
owner: Claude
status: draft
level: beginner
topics: [gcp, postgresql, installation]
last_reviewed:
---

# Create a Cloud SQL instance

On your own server, you install PostgreSQL, set up the disk, backups, and updates. **Cloud SQL** does those for you. In this tutorial you create a PostgreSQL instance, connect to it, and look at what changed for you as a database engineer.

> **Status: draft.** Based on the Google Cloud documentation, checked in December 2026. The steps have not yet been run end to end.

## What you will have at the end

- A Cloud SQL for PostgreSQL 18 instance, `learn-pg`, in the Enterprise edition, in `europe-west1`
- The `postgres` password in Secret Manager, not in a file
- A `psql` session to the instance, and a database, `appdb`

Allow about 40 minutes. Creating the instance takes about 10 minutes.

## Prerequisites

- The [foundations tutorials](../foundations/README.md#stage-7-infrastructure-as-code), or equal experience
- `psql` installed

A `db-g1-small` instance costs about 1 US dollar a day while it runs, plus about 2 US dollars a month for 10 GB of SSD storage. Stop it when you don't use it (step 7).

## Step 1: Learn what Cloud SQL manages

| Google does it | Still your job |
|---|---|
| Install and patch PostgreSQL and the operating system | Choose the version and plan major upgrades |
| Provide the disk, and grow it automatically if you allow it | Choose the size, and watch the cost |
| Take daily backups and keep WAL for point-in-time recovery | Test restores |
| Fail over to a standby, if you turn on high availability | Decide if you need it |
| Collect metrics and logs | Read them, and add alerts |
| | Schema, queries, indexes, users, and permissions |

You **can't** log in to the server, read `postgresql.conf` or `pg_hba.conf`, or become a superuser. The next tutorials show what you do instead.

## Step 2: Choose an edition and version

| | Enterprise | Enterprise Plus |
|---|---|---|
| Availability SLA | 99.95% | 99.99%, including maintenance |
| Machine types | Shared core and dedicated core | Performance-optimized, from 2 vCPUs |
| Point-in-time recovery log retention | Up to 7 days | Up to 35 days |
| Extras | | Data cache, near-zero downtime maintenance |
| Price | Lower | Higher |

Enterprise Plus is the default for new PostgreSQL versions, so always pass `--edition` when you create an instance. This tutorial uses Enterprise with a **shared-core** machine type, which is cheap but has no SLA. Use it for learning only.

List the versions you can choose:

```bash
gcloud config configurations activate learn-dev
gcloud services enable sqladmin.googleapis.com
gcloud sql tiers list --filter="tier~^db-(f1|g1)" --format="table(tier,RAM)"
```

PostgreSQL 18 is the current default. Newer versions may be in preview; don't use a preview version for real work.

## Step 3: Keep the password in Secret Manager

Create the `postgres` password and store it, as in the foundations tutorial [Store a secret](../foundations/store-a-secret.md):

```bash
export DEV_PROJECT=$(gcloud config get-value project)

printf '%s' "$(openssl rand -base64 18)" | gcloud secrets create pg-postgres-password \
  --replication-policy=user-managed --locations=europe-west1 --data-file=-
```

## Step 4: Create the instance

```bash
gcloud sql instances create learn-pg \
  --database-version=POSTGRES_18 \
  --edition=enterprise \
  --tier=db-g1-small \
  --region=europe-west1 \
  --availability-type=zonal \
  --storage-type=SSD \
  --storage-size=10GB \
  --storage-auto-increase \
  --backup-start-time=02:00 \
  --enable-point-in-time-recovery \
  --deletion-protection \
  --root-password="$(gcloud secrets versions access latest --secret=pg-postgres-password)"
```

- `--availability-type=zonal` means no standby. Stage 3 adds high availability.
- `--storage-auto-increase` grows the disk before it fills. The disk can grow but never shrink.
- `--deletion-protection` stops the instance from being deleted by mistake.
- `--root-password` sets the password of the `postgres` user.

The instance gets a public IP, with no networks allowed to connect. Stage 2 replaces it with a private IP.

## Step 5: Connect with psql

```bash
gcloud sql connect learn-pg --user=postgres
```

`gcloud` allows your IP address for five minutes, then starts `psql`. Paste the password when asked:

```bash
gcloud secrets versions access latest --secret=pg-postgres-password ; echo
```

At the `postgres=>` prompt:

```sql
SELECT version();
SHOW data_directory;
CREATE DATABASE appdb;
\l
```

`SHOW data_directory` fails: that is a superuser-only setting. You are not a superuser, even as `postgres`.

## Step 6: Look at the instance

```bash
gcloud sql instances describe learn-pg \
  --format="yaml(databaseVersion,settings.edition,settings.tier,settings.dataDiskSizeGb,ipAddresses,settings.backupConfiguration)"
```

In the console, open **SQL > learn-pg**. Look at the **Overview** charts, **Backups**, and **Cloud SQL Studio**, a query editor in the browser.

## Step 7: Stop and start the instance

```bash
gcloud sql instances patch learn-pg --activation-policy=NEVER
gcloud sql instances patch learn-pg --activation-policy=ALWAYS
```

A stopped instance costs nothing for CPU and memory. You still pay for storage and backups.

## What you learned

- Cloud SQL runs PostgreSQL, the disk, backups, and patches for you. Schema, queries, users, and restore tests stay your job.
- Always choose the edition when you create an instance; Enterprise Plus is the default for new versions.
- You can't log in to the server or become a superuser.

## Exercise

Write down three things you do on your own PostgreSQL server that you can't do on Cloud SQL, and how you would do each one here. Check your list after the next three tutorials.

## Next steps

- Next tutorial: [Change database flags](change-database-flags.md)
- All tutorials for this stage: [Stage 1: Your first managed database](README.md#stage-1-your-first-managed-database)
- Learning path: [Google Cloud for database engineers](../../../../learning-paths/gcp-database-engineer.md#stage-1-your-first-managed-database), stage 1

## Sources

- [Cloud SQL overview](https://docs.cloud.google.com/sql/docs/introduction)
- [Create instances](https://docs.cloud.google.com/sql/docs/postgres/create-instance)
- [Introduction to Cloud SQL editions](https://docs.cloud.google.com/sql/docs/postgres/editions-intro)
- [Database versions and version policies](https://docs.cloud.google.com/sql/docs/postgres/db-versions)
- [Connect from Cloud Shell](https://docs.cloud.google.com/sql/docs/postgres/connect-instance-cloud-shell)
- [Cloud SQL pricing](https://cloud.google.com/sql/pricing)
