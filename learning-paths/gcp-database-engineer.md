---
description: A role path for running, protecting, and migrating databases on Google Cloud, from Cloud SQL for PostgreSQL to AlloyDB and Spanner.
owner: Claude
status: draft
level: intermediate
topics: [gcp, postgresql]
last_reviewed:
---

# Google Cloud for database engineers learning path

This path teaches you to run databases on Google Cloud. It starts with Cloud SQL, the managed PostgreSQL service, and makes it private, recoverable, observable, and fast. It then moves to AlloyDB and Spanner, and shows when another service fits better.

It is a role path in the Google Cloud series. It builds on [Google Cloud foundations](gcp-foundations.md), and doesn't repeat it.

## Who this is for

Database engineers and DBAs who know PostgreSQL and are new to running it on Google Cloud.

## Prerequisites

- The [Google Cloud foundations learning path](gcp-foundations.md), or equal experience with projects, IAM, VPC networks, monitoring, and Terraform
- Stages 1 to 5 of the [PostgreSQL DBA learning path](postgresql-dba.md), or equal experience. Read its stage 7 before you start stage 3 here.
- A Google Cloud project for testing, with billing enabled
- A mentor who reviews your work at the end of each stage

## What you will be able to do

- Create a managed PostgreSQL database that is private, encrypted, and backed up
- Explain what happens during a failover, and test it
- Monitor a database, find slow queries, and plan upgrades
- Explain when AlloyDB or Spanner is worth its cost
- Choose a suitable database service for a workload
- Build databases from code, and migrate a database to Google Cloud with little downtime

## The stages

| Stage | Focus | Level |
|---|---|---|
| [1](#stage-1-your-first-managed-database) | Your first managed database | Beginner |
| [2](#stage-2-access-and-security) | Access and security | Intermediate |
| [3](#stage-3-backup-high-availability-and-disaster-recovery) | Backup, high availability, and disaster recovery | Intermediate |
| [4](#stage-4-monitoring-performance-and-upgrades) | Monitoring, performance, and upgrades | Intermediate |
| [5](#stage-5-alloydb-and-spanner) | AlloyDB and Spanner | Advanced |
| [6](#stage-6-choosing-a-database-service) | Choosing a database service | Advanced |
| [7](#stage-7-automation-and-migration) | Automation and migration | Advanced |

> **Cloud resources cost money while they exist, even when nobody uses them.** Use a test project, set a budget alert first, and delete everything at the end of each practice. Check for leftover replicas, clones, snapshots, and backups. AlloyDB and Spanner cost more than Cloud SQL: create them only for the practice, and delete them the same day.

## Stage 1: Your first managed database

| Topic | What to learn | Resource |
|---|---|---|
| Cloud SQL | What Google runs for you, and what stays your job | [Cloud SQL overview](https://docs.cloud.google.com/sql/docs/introduction) |
| Create | Create an instance | [Create instances](https://docs.cloud.google.com/sql/docs/postgres/create-instance) |
| Editions | How Enterprise and Enterprise Plus differ, and which PostgreSQL versions each one offers | [Editions](https://docs.cloud.google.com/sql/docs/postgres/editions-intro), [Database versions](https://docs.cloud.google.com/sql/docs/postgres/db-versions) |
| Settings | Change database flags instead of `postgresql.conf` | [Database flags](https://docs.cloud.google.com/sql/docs/postgres/flags) |
| Roles | `cloudsqlsuperuser` is not a real superuser | [Users and roles](https://docs.cloud.google.com/sql/docs/postgres/users) |
| Extensions | Which are available | [Extensions](https://docs.cloud.google.com/sql/docs/postgres/extensions) |

**Tutorials:** [Stage 1 tutorials](../knowledge/tutorials/gcp/database-engineer/README.md#stage-1-your-first-managed-database) teach each topic step by step.

**Practice:** create a small PostgreSQL instance, connect with `psql`, and change one setting. Then try three things you do on your own server, such as reading `pg_hba.conf`, becoming a superuser, and installing an extension.

**You are done when** you can list what the provider does for you, what you can no longer do, and what is still your job.

## Stage 2: Access and security

The foundations path taught IAM, private networks, and Secret Manager in general. This stage applies them to a database.

| Topic | What to learn | Resource |
|---|---|---|
| Connections | Compare the ways to connect | [Choose how to connect](https://docs.cloud.google.com/sql/docs/postgres/connection-options) |
| Private access | Keep the database off the public internet | [Private IP](https://docs.cloud.google.com/sql/docs/postgres/private-ip) |
| Auth Proxy | Encrypted connections, authorized through IAM | [Cloud SQL Auth Proxy](https://docs.cloud.google.com/sql/docs/postgres/sql-proxy) |
| Login | Log in with IAM instead of a password | [IAM authentication](https://docs.cloud.google.com/sql/docs/postgres/iam-authentication) |
| Encryption | Require TLS, and use your own key if needed | [SSL/TLS](https://docs.cloud.google.com/sql/docs/postgres/configure-ssl-instance), [CMEK](https://docs.cloud.google.com/sql/docs/postgres/cmek) |
| Audit | Log who read or changed which data | [pgAudit](https://docs.cloud.google.com/sql/docs/postgres/pg-audit) |

**Tutorials:** [Stage 2 tutorials](../knowledge/tutorials/gcp/database-engineer/README.md#stage-2-access-and-security) teach each topic step by step.

**Practice:** create an instance with only a private IP, and connect from a VM in the same network through the Auth Proxy. Log in with IAM, and turn on pgAudit for one table.

**You are done when** the instance has no public IP, an unencrypted connection is refused, no password is stored in a file, and you can find your own query in the audit log.

## Stage 3: Backup, high availability, and disaster recovery

High availability protects you from a failed server or zone. It does not protect you from a wrong `DELETE`, because the standby receives that too. You need both.

| Topic | What to learn | Resource |
|---|---|---|
| Backups | Automated and on-demand backups, and what happens to them when an instance is deleted | [Backups overview](https://docs.cloud.google.com/sql/docs/postgres/backup-recovery/backups) |
| Point-in-time recovery (PITR) | Always restores to a new instance | [Perform PITR](https://docs.cloud.google.com/sql/docs/postgres/backup-recovery/pitr) |
| High availability | A standby in a second zone, kept in step through synchronous disk replication | [High availability](https://docs.cloud.google.com/sql/docs/postgres/high-availability) |
| Read replicas | Spread the read load. A replica can lag behind. | [Replication](https://docs.cloud.google.com/sql/docs/postgres/replication) |
| Disaster recovery | Survive the loss of a region with a cross-region replica | [Disaster recovery](https://docs.cloud.google.com/sql/docs/postgres/intro-to-cloud-sql-disaster-recovery) |

**Tutorials:** [Stage 3 tutorials](../knowledge/tutorials/gcp/database-engineer/README.md#stage-3-backup-high-availability-and-disaster-recovery) teach each topic step by step.

**Practice:** drop a table on purpose, and recover it with PITR. Then trigger a failover while `pgbench` is running. Finally, create a replica in a second region and promote it.

**You are done when** you can say how long the restore, the failover, and the promotion took, whether any data was lost, and what the application noticed.

## Stage 4: Monitoring, performance, and upgrades

| Topic | What to learn | Resource |
|---|---|---|
| Metrics | CPU, memory, disk, connections, and replication lag | [Monitor instances](https://docs.cloud.google.com/sql/docs/postgres/monitor-instance) |
| Slow queries | Find the queries that cause the most load | [Query insights](https://docs.cloud.google.com/sql/docs/postgres/using-query-insights) |
| Connections | Pooling built into Cloud SQL (Enterprise Plus), or your own PgBouncer | [Managed connection pooling](https://docs.cloud.google.com/sql/docs/postgres/managed-connection-pooling) |
| Sizing | Recommendations for instances that are too big or too small | [Overprovisioned](https://docs.cloud.google.com/sql/docs/postgres/recommender-sql-overprovisioned) and [underprovisioned](https://docs.cloud.google.com/sql/docs/postgres/recommender-underprovisioned) instances |
| Maintenance | When Google updates your instance, and how to choose the time | [Maintenance](https://docs.cloud.google.com/sql/docs/postgres/maintenance) |
| Major upgrades | Upgrade in place, and the downtime it needs | [Major version upgrade](https://docs.cloud.google.com/sql/docs/postgres/upgrade-major-db-version-inplace) |

**Tutorials:** [Stage 4 tutorials](../knowledge/tutorials/gcp/database-engineer/README.md#stage-4-monitoring-performance-and-upgrades) teach each topic step by step.

**Practice:** add alerts for CPU, free storage, connections, and replication lag. Generate load with `pgbench`, and find the slowest query with Query insights. Improve it, and measure again. Then write a plan for a major version upgrade.

**You are done when** an alert fired during the load test, you can show the improvement, and your upgrade plan covers testing, expected downtime, and a way back.

## Stage 5: AlloyDB and Spanner

Cloud SQL fits most workloads. These two services exist for the ones it doesn't fit. Learn what they change, so you can recognize when the extra cost is worth it.

| Topic | What to learn | Resource |
|---|---|---|
| AlloyDB | PostgreSQL-compatible, with Google's own storage layer. High availability is built in. | [AlloyDB overview](https://docs.cloud.google.com/alloydb/docs/overview) |
| Reports on live data | The columnar engine speeds up analytical queries without a separate warehouse | [Columnar engine](https://docs.cloud.google.com/alloydb/docs/columnar-engine/about) |
| Read scaling | Read pools behind one endpoint | [Create a read pool](https://docs.cloud.google.com/alloydb/docs/instance-read-pool-create) |
| Spanner | Relational, with writes spread over many servers and regions | [Spanner overview](https://docs.cloud.google.com/spanner/docs/overview) |
| Spanner design | Primary keys that spread writes, and interleaved tables | [Schema design](https://docs.cloud.google.com/spanner/docs/schema-design) |
| PostgreSQL interface | Spanner with PostgreSQL syntax and drivers, and what it doesn't support | [PostgreSQL interface](https://docs.cloud.google.com/spanner/docs/postgresql-interface) |

**Practice:** load the same `pgbench` data into Cloud SQL and AlloyDB, and run the same report query on both, with and without the columnar engine. Then design a Spanner schema for an orders table, and explain why a sequential primary key would be a problem.

**You are done when** you can show the timing difference, explain the Spanner key choice, and say for each service which workload would justify its price.

## Stage 6: Choosing a database service

Start with Cloud SQL, and choose something else only when you can name the reason.

| Topic | What to learn | Resource |
|---|---|---|
| Bigtable | Very large amounts of key-based data, such as time series | [Bigtable](https://docs.cloud.google.com/bigtable/docs/overview) |
| Firestore | Documents for web and mobile apps | [Firestore](https://docs.cloud.google.com/firestore/native/docs) |
| Memorystore | In-memory cache | [Memorystore for Valkey](https://docs.cloud.google.com/memorystore/docs/valkey) |
| BigQuery | Reports and analytics over large data. Owned by the [data engineer path](gcp-data-engineer.md). | [BigQuery](https://docs.cloud.google.com/bigquery/docs/introduction) |
| Feeding analytics | Copy changes from your database to BigQuery, without load on the primary | [Datastream](https://docs.cloud.google.com/datastream/docs/overview) |
| Comparison | Google's own guide to the database services | [Google Cloud databases](https://cloud.google.com/products/databases) |

**Practice:** choose a service for each of these: a small web shop, a session cache, a global ticket booking system, sensor readings from a million devices, and a sales report over five years of data. Write two or three sentences on why, and what it would cost.

**You are done when** your mentor agrees that each choice fits the workload, and that you considered a simpler option first.

## Stage 7: Automation and migration

| Topic | What to learn | Resource |
|---|---|---|
| Terraform | Create instances, users, and flags from code. The basics are in the [foundations path](gcp-foundations.md#stage-7-infrastructure-as-code). | [Cloud SQL in Terraform](https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/sql_database_instance) |
| Migration | Copy the data, keep it in step, then switch over | [Database Migration Service](https://docs.cloud.google.com/database-migration/docs/overview) |
| Other sources | Migrating from Oracle or SQL Server to PostgreSQL, and what changes | [Heterogeneous migrations](https://docs.cloud.google.com/database-migration/docs/oracle-to-postgresql) |
| Cut-over | Plan, rehearse, and keep a way back | [Migration to Google Cloud](https://docs.cloud.google.com/architecture/migration-to-gcp-getting-started) |

**Practice:** build the database from stage 3 with Terraform. Then migrate a PostgreSQL database from your own VM to it with Database Migration Service while `pgbench` is writing, and switch over.

**You are done when** the row counts match, the sequences continue from the right value, and you can say how long writes were stopped.

## Final project

Build a small production-like database, and present it to the team:

- A Cloud SQL instance with a private IP, high availability, PITR, and a cross-region replica
- Everything created with Terraform, with no passwords in the code
- Alerts for CPU, free storage, connections, and replication lag
- A migration of a sample database into it, with the downtime measured
- A cost estimate for one month, and a short note on when you would move to AlloyDB
- A restore test, with the time it took

Your mentor then causes a fault without warning. Find it, fix it, and write down what happened. Delete everything afterwards.

## Evidence of completion

Keep your work in a Git repository, **without passwords, keys, or account numbers**. Copy this checklist there, and let your mentor tick each item:

- [ ] Stage 1: a connection, and a list of differences from your own server
- [ ] Stage 2: a private database that refuses unencrypted connections, with audit logging
- [ ] Stage 3: a point-in-time restore, a timed failover, and a promoted replica
- [ ] Stage 4: tested alerts, a query measured before and after, and an upgrade plan
- [ ] Stage 5: Cloud SQL and AlloyDB compared, and a Spanner key design
- [ ] Stage 6: a service choice explained for five workloads
- [ ] Stage 7: a database built from code, and a rehearsed migration
- [ ] Final project: presented, the fault resolved, and everything deleted

## Next steps

- Prepare for the [Professional Cloud Database Engineer](https://cloud.google.com/learn/certification/cloud-database-engineer) certification
- Go deeper with a specialization: [High availability](postgresql-high-availability.md), [DBRE](postgresql-dbre.md), or [Migration and upgrades](postgresql-migration.md)
- Learn where your data goes next in the [data engineer path](gcp-data-engineer.md)
- The same stages exist for [AWS](aws-database-engineer.md) and [Alibaba Cloud](alibaba-cloud-database-engineer.md)
