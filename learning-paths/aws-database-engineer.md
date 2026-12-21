---
description: A role path for running, protecting, and migrating databases on AWS, from Amazon RDS for PostgreSQL to Aurora and Aurora DSQL.
owner: Claude
status: draft
level: intermediate
topics: [aws, postgresql]
last_reviewed:
---

# AWS for database engineers learning path

This path teaches you to run databases on AWS. It starts with Amazon RDS for PostgreSQL and makes it private, recoverable, observable, and fast. It then moves to Aurora and Aurora DSQL, and shows when another service fits better.

It is a role path in the AWS series. It builds on [AWS foundations](aws-foundations.md), and doesn't repeat it.

## Who this is for

Database engineers and DBAs who know PostgreSQL and are new to running it on AWS.

## Prerequisites

- The [AWS foundations learning path](aws-foundations.md), or equal experience with accounts, IAM, VPC networks, CloudWatch, and Terraform
- Stages 1 to 5 of the [PostgreSQL DBA learning path](postgresql-dba.md), or equal experience. Read its stage 7 before you start stage 3 here.
- An AWS account for testing
- A mentor who reviews your work at the end of each stage

## What you will be able to do

- Create a managed PostgreSQL database that is private, encrypted, and backed up
- Explain what happens during a failover, and test it
- Monitor a database, find slow queries, and plan upgrades
- Explain when Aurora or Aurora DSQL is worth its cost
- Choose a suitable database service for a workload
- Build databases from code, and migrate a database to AWS with little downtime

## The stages

| Stage | Focus | Level |
|---|---|---|
| [1](#stage-1-your-first-managed-database) | Your first managed database | Beginner |
| [2](#stage-2-access-and-security) | Access and security | Intermediate |
| [3](#stage-3-backup-high-availability-and-disaster-recovery) | Backup, high availability, and disaster recovery | Intermediate |
| [4](#stage-4-monitoring-performance-and-upgrades) | Monitoring, performance, and upgrades | Intermediate |
| [5](#stage-5-aurora-and-aurora-dsql) | Aurora and Aurora DSQL | Advanced |
| [6](#stage-6-choosing-a-database-service) | Choosing a database service | Advanced |
| [7](#stage-7-automation-and-migration) | Automation and migration | Advanced |

> **Cloud resources cost money while they exist, even when nobody uses them.** Use a test account, set a budget alert first, and delete everything at the end of each practice. Check for leftover replicas, snapshots, and Multi-AZ standbys. Aurora costs more than RDS: create it only for the practice, and delete it the same day.

## Stage 1: Your first managed database

| Topic | What to learn | Resource |
|---|---|---|
| Amazon RDS | What the service does, and what stays your job | [What is Amazon RDS?](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html) |
| First instance | Create one, and connect | [Create and connect](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_GettingStarted.CreatingConnecting.PostgreSQL.html) |
| Versions | Which PostgreSQL versions are offered, and for how long | [PostgreSQL versions on RDS](https://docs.aws.amazon.com/AmazonRDS/latest/PostgreSQLReleaseNotes/postgresql-versions.html) |
| Settings | Use parameter groups instead of `postgresql.conf` | [Parameter groups](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_WorkingWithParamGroups.html) |
| Roles | `rds_superuser` is not a real superuser | [Roles and permissions](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Appendix.PostgreSQL.CommonDBATasks.Roles.html) |
| Extensions | Which are available | [Extensions](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Appendix.PostgreSQL.CommonDBATasks.Extensions.html) |

**Practice:** create a small PostgreSQL instance, connect with `psql`, and change one setting. Then try three things you do on your own server, such as reading `pg_hba.conf`, becoming a superuser, and installing an extension.

**You are done when** you can list what the provider does for you, what you can no longer do, and what is still your job.

## Stage 2: Access and security

The foundations path taught IAM, private networks, and Secrets Manager in general. This stage applies them to a database.

| Topic | What to learn | Resource |
|---|---|---|
| Private access | Keep the database off the public internet | [RDS in a VPC](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_VPC.WorkingWithRDSInstanceinaVPC.html) |
| Firewall | Allow only the servers that need access | [Security groups](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Overview.RDSSecurityGroups.html) |
| Login | Log in with IAM instead of a password | [IAM database authentication](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/UsingWithRDS.IAMDBAuth.html) |
| Secrets | Let AWS store and rotate the main password | [RDS and Secrets Manager](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/rds-secrets-manager.html) |
| Encryption | Require TLS, and encrypt the storage with your own key if needed | [SSL with PostgreSQL](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/PostgreSQL.Concepts.General.SSL.html), [Encryption at rest](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Overview.Encryption.html) |
| Audit | Log who read or changed which data | [pgAudit on RDS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Appendix.PostgreSQL.CommonDBATasks.pgaudit.html) |

**Practice:** create an instance without public access, and connect from an instance in the same VPC through Session Manager. Log in with IAM, and turn on pgAudit for one table.

**You are done when** only that instance can reach the database, an unencrypted connection is refused, no password is stored in a file, and you can find your own query in the audit log.

## Stage 3: Backup, high availability, and disaster recovery

Multi-AZ protects you from a failed server or Availability Zone. It does not protect you from a wrong `DELETE`, because the standby receives that too. You need both.

| Topic | What to learn | Resource |
|---|---|---|
| Backups | Automated backups and snapshots, and what happens to them when an instance is deleted | [Introduction to backups](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_WorkingWithAutomatedBackups.html) |
| Point-in-time recovery (PITR) | Always restores to a new instance | [Restore to a specified time](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_PIT.html) |
| Multi-AZ | One standby that serves no reads, or a cluster with two readable standbys | [Multi-AZ deployments](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.html) |
| Read replicas | Spread the read load. Replication is asynchronous, so a replica can lag behind. | [Read replicas](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ReadRepl.html) |
| Disaster recovery | Survive the loss of a region with cross-region replicas or backups | [Cross-Region read replicas](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ReadRepl.XRgn.html), [Cross-Region automated backups](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ReplicateBackups.html) |

**Practice:** drop a table on purpose, and recover it with PITR. Then reboot a Multi-AZ instance with failover while `pgbench` is running. Finally, create a replica in a second region and promote it.

**You are done when** you can say how long the restore, the failover, and the promotion took, whether any data was lost, and what the application noticed.

## Stage 4: Monitoring, performance, and upgrades

| Topic | What to learn | Resource |
|---|---|---|
| Metrics | CPU, memory, storage, connections, and replica lag in CloudWatch | [Monitoring RDS with CloudWatch](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/monitoring-cloudwatch.html) |
| Slow queries | Find the queries and waits that cause the most load | [Database Insights](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_DatabaseInsights.html) |
| Operating system | Per-process CPU and memory | [Enhanced Monitoring](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_Monitoring.OS.html) |
| Connections | Pool connections with RDS Proxy, or your own PgBouncer | [RDS Proxy](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/rds-proxy.html) |
| Maintenance | When AWS updates your instance, and how to choose the time | [Maintaining a DB instance](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_UpgradeDBInstance.Maintenance.html) |
| Major upgrades | What to check first, and the downtime it needs | [Upgrade PostgreSQL](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_UpgradeDBInstance.PostgreSQL.html) |
| Safer changes | Test on a copy, then switch over | [Blue/green deployments](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/blue-green-deployments.html) |

**Practice:** add alarms for CPU, free storage, connections, and replica lag. Generate load with `pgbench`, and find the slowest query with Database Insights. Improve it, and measure again. Then write a plan for a major version upgrade with a blue/green deployment.

**You are done when** an alarm fired during the load test, you can show the improvement, and your upgrade plan covers testing, expected downtime, and a way back.

## Stage 5: Aurora and Aurora DSQL

RDS fits most workloads. These two services exist for the ones it doesn't fit. Learn what they change, so you can recognize when the extra cost is worth it.

| Topic | What to learn | Resource |
|---|---|---|
| Aurora | PostgreSQL-compatible, with storage shared by all instances and copied across three Availability Zones | [What is Aurora?](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/CHAP_AuroraOverview.html), [Aurora storage](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Overview.StorageReliability.html) |
| Scaling | Readers behind one endpoint, and capacity that follows the load | [Aurora endpoints](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Overview.Endpoints.html), [Aurora Serverless v2](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2.html) |
| Several regions | A copy in other regions, with fast promotion | [Aurora Global Database](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-global-database.html) |
| Fast copies | Clones that share storage until they change | [Aurora cloning](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Managing.Clone.html) |
| Aurora DSQL | Serverless, distributed SQL that writes in several regions | [What is Aurora DSQL?](https://docs.aws.amazon.com/aurora-dsql/latest/userguide/what-is-aurora-dsql.html) |
| DSQL limits | Which PostgreSQL features it does not support, and how transactions behave | [Unsupported PostgreSQL features](https://docs.aws.amazon.com/aurora-dsql/latest/userguide/working-with-postgresql-compatibility-unsupported-features.html) |

**Practice:** load the same `pgbench` data into RDS and Aurora, run the same load on both, and clone the Aurora cluster. Then take a schema from stage 1 and list what would have to change to run it on Aurora DSQL.

**You are done when** you can show the difference in speed and in cost, explain how long the clone took and why, and say for each service which workload would justify its price.

## Stage 6: Choosing a database service

Start with RDS, and choose something else only when you can name the reason. This guide compares them: [Choosing an AWS database service](https://docs.aws.amazon.com/decision-guides/latest/databases-on-aws-how-to-choose/databases-on-aws-how-to-choose.html).

| Topic | What to learn | Resource |
|---|---|---|
| DynamoDB | Key-based data at large scale. Design it from the queries. | [NoSQL design](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-general-nosql-design.html), [DynamoDB learning path](dynamodb.md) |
| ElastiCache | In-memory cache, with Valkey or Redis OSS | [What is ElastiCache?](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/WhatIs.html) |
| DocumentDB | Documents, compatible with MongoDB | [Amazon DocumentDB](https://docs.aws.amazon.com/documentdb/latest/developerguide/what-is.html) |
| Other engines | Graphs, time series, and wide rows | [Neptune](https://docs.aws.amazon.com/neptune/latest/userguide/intro.html), [Timestream](https://docs.aws.amazon.com/timestream/latest/developerguide/what-is-timestream.html), [Keyspaces](https://docs.aws.amazon.com/keyspaces/latest/devguide/what-is-keyspaces.html) |
| Redshift | Reports and analytics over large data. Owned by the [data engineer path](aws-data-engineer.md). | [What is Redshift?](https://docs.aws.amazon.com/redshift/latest/mgmt/welcome.html) |
| Feeding analytics | Copy changes from Aurora or RDS to Redshift without building a pipeline | [Zero-ETL integrations](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/zero-etl.html) |

**Practice:** choose a service for each of these: a small web shop, a session cache, a global ticket booking system, sensor readings from a million devices, and a sales report over five years of data. Write two or three sentences on why, and what it would cost.

**You are done when** your mentor agrees that each choice fits the workload, and that you considered a simpler option first.

## Stage 7: Automation and migration

| Topic | What to learn | Resource |
|---|---|---|
| Terraform | Create instances, parameter groups, and users from code. The basics are in the [foundations path](aws-foundations.md#stage-7-infrastructure-as-code). | [RDS in Terraform](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/db_instance) |
| Migration | Copy the data, keep it in step, then switch over | [Database Migration Service](https://docs.aws.amazon.com/dms/latest/userguide/Welcome.html) |
| Other sources | Converting Oracle or SQL Server schemas to PostgreSQL | [DMS Schema Conversion](https://docs.aws.amazon.com/dms/latest/userguide/CHAP_SchemaConversion.html) |
| Cut-over | Plan, rehearse, and keep a way back | [Database migration strategy (PDF)](https://docs.aws.amazon.com/prescriptive-guidance/latest/strategy-database-migration/strategy-database-migration.pdf) |
| Design review | Check a design for reliability | [Well-Architected: reliability](https://docs.aws.amazon.com/wellarchitected/latest/framework/reliability.html) |

**Practice:** build the database from stage 3 with Terraform. Then migrate a PostgreSQL database from your own VM to it with DMS while `pgbench` is writing, and switch over.

**You are done when** the row counts match, the sequences continue from the right value, and you can say how long writes were stopped.

## Final project

Build a small production-like database, and present it to the team:

- An RDS or Aurora database without public access, with Multi-AZ, PITR, and a cross-region replica
- Everything created with Terraform, with no passwords in the code
- Alarms for CPU, free storage, connections, and replica lag
- A migration of a sample database into it, with the downtime measured
- A cost estimate for one month, and a short note on when you would move to Aurora
- A restore test, with the time it took

Your mentor then causes a fault without warning. Find it, fix it, and write down what happened. Delete everything afterwards.

## Evidence of completion

Keep your work in a Git repository, **without passwords, keys, or account numbers**. Copy this checklist there, and let your mentor tick each item:

- [ ] Stage 1: a connection, and a list of differences from your own server
- [ ] Stage 2: a private database that refuses unencrypted connections, with audit logging
- [ ] Stage 3: a point-in-time restore, a timed failover, and a promoted replica
- [ ] Stage 4: tested alarms, a query measured before and after, and an upgrade plan
- [ ] Stage 5: RDS and Aurora compared, and a schema checked for Aurora DSQL
- [ ] Stage 6: a service choice explained for five workloads
- [ ] Stage 7: a database built from code, and a rehearsed migration
- [ ] Final project: presented, the fault resolved, and everything deleted

## Next steps

- AWS has no database certification since the Database Specialty exam was retired. Prepare for the [Solutions Architect – Associate](https://aws.amazon.com/certification/certified-solutions-architect-associate/) instead, and take the free database courses on [AWS Skill Builder](https://skillbuilder.aws/).
- Go deeper with a specialization: [High availability](postgresql-high-availability.md), [DBRE](postgresql-dbre.md), or [Migration and upgrades](postgresql-migration.md)
- Learn where your data goes next in the [data engineer path](aws-data-engineer.md)
- The same stages exist for [Google Cloud](gcp-database-engineer.md) and [Alibaba Cloud](alibaba-cloud-database-engineer.md)
