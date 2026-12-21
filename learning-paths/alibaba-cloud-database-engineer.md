---
description: A role path for running, protecting, and migrating databases on Alibaba Cloud, from ApsaraDB RDS for PostgreSQL to PolarDB.
owner: Claude
status: draft
level: intermediate
topics: [alibaba-cloud, postgresql]
last_reviewed:
---

# Alibaba Cloud for database engineers learning path

This path teaches you to run databases on Alibaba Cloud. It starts with ApsaraDB RDS for PostgreSQL and makes it private, recoverable, observable, and fast. It then moves to PolarDB, and shows when another service fits better.

It is a role path in the Alibaba Cloud series. It builds on [Alibaba Cloud foundations](alibaba-cloud-foundations.md), and doesn't repeat it.

## Who this is for

Database engineers and DBAs who know PostgreSQL and are new to running it on Alibaba Cloud.

## Prerequisites

- The [Alibaba Cloud foundations learning path](alibaba-cloud-foundations.md), or equal experience with accounts, RAM, VPC networks, CloudMonitor, and Terraform
- Stages 1 to 5 of the [PostgreSQL DBA learning path](postgresql-dba.md), or equal experience. Read its stage 7 before you start stage 3 here.
- An Alibaba Cloud account for testing
- A mentor who reviews your work at the end of each stage

## What you will be able to do

- Create a managed PostgreSQL database that is private, encrypted, and backed up
- Explain what happens during a failover, and test it
- Monitor a database, find slow queries, and plan upgrades
- Explain when PolarDB or a distributed database is worth its cost
- Choose a suitable database service for a workload
- Build databases from code, and migrate a database to Alibaba Cloud with little downtime

## The stages

| Stage | Focus | Level |
|---|---|---|
| [1](#stage-1-your-first-managed-database) | Your first managed database | Beginner |
| [2](#stage-2-access-and-security) | Access and security | Intermediate |
| [3](#stage-3-backup-high-availability-and-disaster-recovery) | Backup, high availability, and disaster recovery | Intermediate |
| [4](#stage-4-monitoring-performance-and-upgrades) | Monitoring, performance, and upgrades | Intermediate |
| [5](#stage-5-polardb-and-distributed-databases) | PolarDB and distributed databases | Advanced |
| [6](#stage-6-choosing-a-database-service) | Choosing a database service | Advanced |
| [7](#stage-7-automation-and-migration) | Automation and migration | Advanced |

> **Cloud resources cost money while they exist, even when nobody uses them.** Use a test account, set a budget alert first, and delete everything at the end of each practice. Choose pay-as-you-go, not subscription, for practice instances. Check for leftover read-only instances and backups. PolarDB costs more than RDS: create it only for the practice, and release it the same day.

## Stage 1: Your first managed database

| Topic | What to learn | Resource |
|---|---|---|
| ApsaraDB RDS | What the service does, and what stays your job | [Introduction](https://www.alibabacloud.com/help/en/rds/apsaradb-rds-for-postgresql/what-is-apsaradb-rds-for-postgresql) |
| First instance | Create one, and connect | [Create an instance](https://www.alibabacloud.com/help/en/rds/apsaradb-rds-for-postgresql/create-an-apsaradb-rds-for-postgresql-instance-1), [Connect](https://www.alibabacloud.com/help/en/rds/apsaradb-rds-for-postgresql/connect-to-an-apsaradb-rds-for-postgresql-instance) |
| Editions | Basic, High-availability, and Cluster. Features differ by edition and PostgreSQL version, so check before you create. | [Features by version](https://www.alibabacloud.com/help/en/rds/apsaradb-rds-for-postgresql/features-of-apsaradb-rds-for-postgresql) |
| Settings | Change parameters in the console instead of `postgresql.conf` | [Set parameters](https://www.alibabacloud.com/help/en/rds/apsaradb-rds-for-postgresql/modify-the-parameters-of-an-apsaradb-rds-for-postgresql-instance) |
| Accounts | A privileged account is not a real superuser | [Create an account and a database](https://www.alibabacloud.com/help/en/rds/apsaradb-rds-for-postgresql/create-a-database-and-an-account-on-an-apsaradb-rds-for-postgresql-instance) |
| Extensions | Which are available | [Extensions](https://www.alibabacloud.com/help/en/rds/apsaradb-rds-for-postgresql/extensions-supported-by-apsaradb-rds-for-postgresql) |

**Practice:** create a small PostgreSQL instance, connect with `psql`, and change one setting. Then try three things you do on your own server, such as reading `pg_hba.conf`, becoming a superuser, and installing an extension.

**You are done when** you can list what the provider does for you, what you can no longer do, and what is still your job.

## Stage 2: Access and security

The foundations path taught RAM, private networks, and KMS in general. This stage applies them to a database.

| Topic | What to learn | Resource |
|---|---|---|
| IP whitelist | Allow only the servers that need access. Never allow `0.0.0.0/0`. | [Configure a whitelist](https://www.alibabacloud.com/help/en/rds/apsaradb-rds-for-postgresql/configure-an-ip-address-whitelist-for-an-apsaradb-rds-for-postgresql-instance) |
| Permissions | Separate owner, read-write, and read-only users | [Configure permissions](https://www.alibabacloud.com/help/en/rds/apsaradb-rds-for-postgresql/configure-user-permissions-for-an-apsaradb-rds-for-postgresql-instance) |
| Encryption | Turn on SSL and require it, and encrypt storage with your own key if needed | [SSL encryption](https://www.alibabacloud.com/help/en/rds/apsaradb-rds-for-postgresql/configure-ssl-encryption-for-an-apsaradb-rds-for-postgresql-instance), [Key Management Service](https://www.alibabacloud.com/help/en/kms/) |
| Central access | Log in through Data Management (DMS) with approvals and audit, instead of sharing passwords | [Data Management (DMS)](https://www.alibabacloud.com/help/en/dms/product-overview/what-is-dms) |
| Audit | Log who ran which statement | [SQL Explorer and Audit](https://www.alibabacloud.com/help/en/rds/apsaradb-rds-for-postgresql/use-the-sql-explorer-and-audit-feature-on-an-apsaradb-rds-for-postgresql-instance) |

**Practice:** create an instance without a public endpoint, and connect from an instance in the same VPC. Add a user that can only read, and turn on SQL auditing.

**You are done when** only that server can reach the database, an unencrypted connection is refused, the read-only user cannot change data, and you can find your own query in the audit log.

## Stage 3: Backup, high availability, and disaster recovery

High availability protects you from a failed server. It does not protect you from a wrong `DELETE`, because the standby receives that too. You need both.

| Topic | What to learn | Resource |
|---|---|---|
| Backups | Automatic and manual backups, and log backup | [Back up an instance](https://www.alibabacloud.com/help/en/rds/apsaradb-rds-for-postgresql/back-up-an-apsaradb-rds-for-postgresql-instance) |
| Point-in-time recovery (PITR) | Restores to a new instance. Needs log backup, which Basic Edition does not have. | [Restore data](https://www.alibabacloud.com/help/en/rds/apsaradb-rds-for-postgresql/restore-data-of-an-apsaradb-rds-for-postgresql-instance) |
| High availability | A standby that takes over automatically, but serves no reads | [High-availability Edition](https://www.alibabacloud.com/help/en/rds/apsaradb-rds-for-postgresql/rds-high-availability-edition) |
| Replication mode | Speed versus safety: asynchronous replication can lose recent data in a failover | [Change the replication mode](https://www.alibabacloud.com/help/en/rds/apsaradb-rds-for-postgresql/change-the-data-replication-mode-of-an-apsaradb-rds-for-postgresql-instance) |
| Read-only instances | Spread the read load | [Read-only instances](https://www.alibabacloud.com/help/en/rds/apsaradb-rds-for-postgresql/rds-for-postgresql-read-only-instances) |
| Disaster recovery | Survive the loss of a region with cross-region backups, or a copy kept in step by DTS | [Cross-region backup](https://www.alibabacloud.com/help/en/rds/apsaradb-rds-for-postgresql/use-the-cross-region-backup-feature-for-an-apsaradb-rds-for-postgresql-instance), [Data Transmission Service](https://www.alibabacloud.com/help/en/dts/product-overview/what-is-dts) |

**Practice:** drop a table on purpose, and recover it with PITR. Then [switch over](https://www.alibabacloud.com/help/en/rds/apsaradb-rds-for-postgresql/switch-workloads-over-between-primary-and-secondary-apsaradb-rds-for-postgresql-instances) to the standby while `pgbench` is running. Finally, restore a cross-region backup in a second region.

**You are done when** you can say how long the restore, the switchover, and the cross-region restore took, which replication mode you used, and what the application noticed.

## Stage 4: Monitoring, performance, and upgrades

| Topic | What to learn | Resource |
|---|---|---|
| Metrics and alerts | CPU, storage, connections, and replication delay, with alert rules | [CloudMonitor](https://www.alibabacloud.com/help/en/cms/), [Enhanced monitoring](https://www.alibabacloud.com/help/en/rds/apsaradb-rds-for-postgresql/view-the-enhanced-monitoring-metrics-of-an-apsaradb-rds-for-postgresql-instance) |
| Load | See which queries and waits cause the most load | [Performance Insight](https://www.alibabacloud.com/help/en/rds/apsaradb-rds-for-postgresql/use-the-performance-insight-feature-for-an-apsaradb-rds-for-postgresql-instance) |
| Slow queries | Find and study slow SQL | [Slow SQL](https://www.alibabacloud.com/help/en/rds/apsaradb-rds-for-postgresql/use-the-slow-query-log-analysis-feature-for-an-apsaradb-rds-for-postgresql-instance) |
| Automatic diagnosis | Suggestions for indexes, sizing, and problems | [Database Autonomy Service (DAS)](https://www.alibabacloud.com/help/en/das/product-overview/what-is-das) |
| Maintenance | Choose when Alibaba Cloud may work on your instance | [Maintenance window](https://www.alibabacloud.com/help/en/rds/apsaradb-rds-for-postgresql/set-the-maintenance-window-of-an-apsaradb-rds-for-postgresql-instance) |
| Major upgrades | Upgrade options, and the downtime each needs | [Major version upgrade](https://www.alibabacloud.com/help/en/rds/apsaradb-rds-for-postgresql/upgrade-the-major-engine-version-of-an-apsaradb-rds-for-postgresql-instance) |

**Practice:** add alert rules for CPU, free storage, connections, and replication delay. Generate load with `pgbench`, and find the slowest query with the tools above. Improve it, and measure again. Then write a plan for a major version upgrade.

**You are done when** an alert fired during the load test, you can show the improvement, and your upgrade plan covers testing, expected downtime, and a way back.

## Stage 5: PolarDB and distributed databases

ApsaraDB RDS fits most workloads. These services exist for the ones it doesn't fit. Learn what they change, so you can recognize when the extra cost is worth it.

| Topic | What to learn | Resource |
|---|---|---|
| PolarDB for PostgreSQL | PostgreSQL-compatible. All nodes share one copy of the data, so adding a read-only node needs no copying. Check which versions it offers. | [What is PolarDB for PostgreSQL?](https://www.alibabacloud.com/help/en/polardb/polardb-for-postgresql/what-is-polardb-pg-enterprise), [Architecture](https://www.alibabacloud.com/help/en/polardb/polardb-for-postgresql/polardb-for-postgresql-architecture) |
| Scaling | Read-only nodes behind one endpoint, and capacity that follows the load | [PolarDB for PostgreSQL](https://www.alibabacloud.com/help/en/polardb/polardb-for-postgresql/) |
| Distributed SQL | Data and writes spread over many nodes. PolarDB-X is compatible with MySQL, not PostgreSQL, so moving to it changes the engine. | [PolarDB-X](https://www.alibabacloud.com/help/en/polardb/polardb-for-xscale/) |
| Analytics on PostgreSQL | A PostgreSQL-based warehouse for large reports | [AnalyticDB for PostgreSQL](https://www.alibabacloud.com/help/en/analyticdb/analyticdb-for-postgresql/) |

**Practice:** load the same `pgbench` data into RDS and PolarDB for PostgreSQL, run the same load on both, and add a read-only node to PolarDB while the load runs. Then list what would change if the application moved to a distributed database.

**You are done when** you can show the difference in speed and in cost, say how long the new node took and why, and say for each service which workload would justify its price.

## Stage 6: Choosing a database service

Start with ApsaraDB RDS, and choose something else only when you can name the reason.

| Topic | What to learn | Resource |
|---|---|---|
| Tair | In-memory cache, compatible with Redis | [What is Tair?](https://www.alibabacloud.com/help/en/redis/product-overview/what-is-apsaradb-for-redis) |
| ApsaraDB for MongoDB | Documents | [ApsaraDB for MongoDB](https://www.alibabacloud.com/help/en/mongodb/) |
| Lindorm | Very large amounts of data, such as time series and device data | [Lindorm](https://www.alibabacloud.com/help/en/lindorm/) |
| Tablestore | Key-based data at large scale, without servers to manage | [Tablestore](https://www.alibabacloud.com/help/en/tablestore/) |
| MaxCompute and AnalyticDB | Reports and analytics over large data. Owned by the [data engineer path](alibaba-cloud-data-engineer.md). | [MaxCompute](https://www.alibabacloud.com/help/en/maxcompute/), [AnalyticDB](https://www.alibabacloud.com/help/en/analyticdb/) |
| Feeding analytics | Copy changes from your database to the warehouse | [Data Transmission Service](https://www.alibabacloud.com/help/en/dts/product-overview/what-is-dts) |

**Practice:** choose a service for each of these: a small web shop, a session cache, a global ticket booking system, sensor readings from a million devices, and a sales report over five years of data. Write two or three sentences on why, and what it would cost.

**You are done when** your mentor agrees that each choice fits the workload, and that you considered a simpler option first.

## Stage 7: Automation and migration

| Topic | What to learn | Resource |
|---|---|---|
| Terraform | Create instances, accounts, and parameters from code. The basics are in the [foundations path](alibaba-cloud-foundations.md#stage-7-infrastructure-as-code). | [RDS in Terraform](https://registry.terraform.io/providers/aliyun/alicloud/latest/docs/resources/db_instance) |
| Migration | Copy the data, keep it in step, then switch over | [Data Transmission Service (DTS)](https://www.alibabacloud.com/help/en/dts/product-overview/what-is-dts) |
| Other sources | Moving Oracle databases to an Oracle-compatible PostgreSQL engine, and what changes | [PolarDB for PostgreSQL (Compatible with Oracle)](https://www.alibabacloud.com/help/en/polardb/polardb-for-oracle/) |
| Managing many databases | Central access and change control, and automatic diagnosis | [Data Management (DMS)](https://www.alibabacloud.com/help/en/dms/product-overview/what-is-dms), [Database Autonomy Service (DAS)](https://www.alibabacloud.com/help/en/das/product-overview/what-is-das) |

**Practice:** build the database from stage 3 with Terraform. Then migrate a PostgreSQL database from your own VM to it with DTS while `pgbench` is writing, and switch over. On Alibaba Cloud, DMS means Data Management. The migration service is DTS.

**You are done when** the row counts match, the sequences continue from the right value, and you can say how long writes were stopped.

## Final project

Build a small production-like database, and present it to the team:

- An ApsaraDB RDS instance without a public endpoint, with High-availability Edition, PITR, and cross-region backups
- Everything created with Terraform, with no passwords in the code
- Alert rules for CPU, free storage, connections, and replication delay
- A migration of a sample database into it, with the downtime measured
- A cost estimate for one month, and a short note on when you would move to PolarDB
- A restore test, with the time it took

Your mentor then causes a fault without warning. Find it, fix it, and write down what happened. Release everything afterwards.

## Evidence of completion

Keep your work in a Git repository, **without passwords, keys, or account numbers**. Copy this checklist there, and let your mentor tick each item:

- [ ] Stage 1: a connection, and a list of differences from your own server
- [ ] Stage 2: a private database that refuses unencrypted connections, with SQL auditing
- [ ] Stage 3: a point-in-time restore, a timed switchover, and a cross-region restore
- [ ] Stage 4: tested alerts, a query measured before and after, and an upgrade plan
- [ ] Stage 5: RDS and PolarDB compared, and the changes for a distributed database listed
- [ ] Stage 6: a service choice explained for five workloads
- [ ] Stage 7: a database built from code, and a rehearsed migration
- [ ] Final project: presented, the fault resolved, and everything released

## Next steps

- Take database courses and certifications at [Alibaba Cloud Academy](https://edu.alibabacloud.com/certification)
- Go deeper with a specialization: [High availability](postgresql-high-availability.md), [DBRE](postgresql-dbre.md), or [Migration and upgrades](postgresql-migration.md)
- Learn where your data goes next in the [data engineer path](alibaba-cloud-data-engineer.md)
- The same stages exist for [Google Cloud](gcp-database-engineer.md) and [AWS](aws-database-engineer.md)
