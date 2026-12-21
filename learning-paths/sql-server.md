---
description: A step-by-step path from installing SQL Server 2025 to backup, tuning, and availability groups.
owner: Claude
status: draft
level: beginner
topics: [sql-server]
last_reviewed:
---

# Microsoft SQL Server learning path

This path teaches you to run Microsoft SQL Server. It uses SQL Server 2025, which runs on Windows, Linux, and in containers. The practices use Linux, so that you can work with the tools you already know.

## Who this is for

Database engineers who will look after SQL Server.

## Prerequisites

- Stages 1 and 2 of the [PostgreSQL DBA learning path](postgresql-dba.md), or equal experience with Linux and SQL
- Docker or a Linux VM with at least 4 GB of memory
- A mentor who reviews your work at the end of each stage

## What you will be able to do

- Install and secure an instance
- Choose a recovery model, and restore to a point in time
- Find blocked sessions and slow queries
- Explain availability groups, and test a failover

## The stages

| Stage | Focus | Level |
|---|---|---|
| [1](#stage-1-first-steps) | First steps | Beginner |
| [2](#stage-2-how-sql-server-works) | How SQL Server works | Intermediate |
| [3](#stage-3-security) | Security | Intermediate |
| [4](#stage-4-backup-and-maintenance) | Backup and maintenance | Intermediate |
| [5](#stage-5-performance-and-availability) | Performance and availability | Advanced |

> **Practice only on your own computer or VMs**, with invented data, never on shared or production servers. The [Developer editions](https://learn.microsoft.com/en-us/sql/sql-server/editions-and-components-of-sql-server-2025) are free for development and testing, but not for production.

## Stage 1: First steps

| Topic | What to learn | Resource |
|---|---|---|
| Installation | Run SQL Server on Linux or in a container | [Install on RHEL](https://learn.microsoft.com/en-us/sql/linux/quickstart-install-connect-red-hat), [Run in Docker](https://learn.microsoft.com/en-us/sql/linux/quickstart-install-connect-docker) |
| Tools | `sqlcmd`, or SQL Server Management Studio (SSMS) on Windows | [SSMS](https://learn.microsoft.com/en-us/ssms/sql-server-management-studio-ssms) |
| T-SQL | Create objects, and query them | [T-SQL tutorial](https://learn.microsoft.com/en-us/sql/t-sql/tutorial-writing-transact-sql-statements) |
| System databases | What `master`, `model`, `msdb`, and `tempdb` are for | [System databases](https://learn.microsoft.com/en-us/sql/relational-databases/databases/system-databases) |

**Tutorials:** [Stage 1 tutorials](../knowledge/tutorials/sql-server/README.md#stage-1-first-steps) teach each topic step by step.

**Practice:** install SQL Server, and create a small shop database with data.

**You are done when** you can connect with `sqlcmd`, and say what each system database does.

## Stage 2: How SQL Server works

| Topic | What to learn | Resource |
|---|---|---|
| Storage | Pages, extents, and files | [Pages and extents](https://learn.microsoft.com/en-us/sql/relational-databases/pages-and-extents-architecture-guide) |
| Transaction log | Why it grows, and what lets it be reused | [Transaction log](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-transaction-log-architecture-and-management-guide) |
| Memory and `tempdb` | The buffer pool, and shared temporary space | [Memory](https://learn.microsoft.com/en-us/sql/relational-databases/memory-management-architecture-guide), [tempdb](https://learn.microsoft.com/en-us/sql/relational-databases/databases/tempdb-database) |
| Locks | Blocking, deadlocks, and row versioning | [Locking and row versioning](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-transaction-locking-and-row-versioning-guide) |

**Practice:** let one session block another, and find the blocker. Then turn on `READ_COMMITTED_SNAPSHOT`, and try again.

**You are done when** you can explain why readers no longer wait for writers, and how this compares with PostgreSQL.

## Stage 3: Security

| Topic | What to learn | Resource |
|---|---|---|
| Access | A login connects to the server. A user works in one database. | [Permissions](https://learn.microsoft.com/en-us/sql/relational-databases/security/authentication-access/getting-started-with-database-engine-permissions) |
| Hardening | Reduce what an attacker can reach | [Securing SQL Server](https://learn.microsoft.com/en-us/sql/relational-databases/security/securing-sql-server) |
| Encryption | Encrypt data files. Back up the certificate, or you cannot restore. | [Transparent data encryption](https://learn.microsoft.com/en-us/sql/relational-databases/security/encryption/transparent-data-encryption) |

**Practice:** create an application login and a read-only login. Stop using `sa` for daily work.

**You are done when** the read-only login cannot change data, and `sa` is disabled.

## Stage 4: Backup and maintenance

| Topic | What to learn | Resource |
|---|---|---|
| Recovery models | Simple, full, and bulk-logged. Simple cannot restore to a point in time. | [Recovery models](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/recovery-models-sql-server) |
| Backups | Full, differential, and log backups | [Back up and restore](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/back-up-and-restore-of-sql-server-databases) |
| Integrity | Check for corruption regularly | [DBCC CHECKDB](https://learn.microsoft.com/en-us/sql/t-sql/database-console-commands/dbcc-checkdb-transact-sql) |
| Jobs | Schedule the work | [SQL Server Agent](https://learn.microsoft.com/en-us/ssms/agent/sql-server-agent), [Maintenance scripts by Ola Hallengren](https://ola.hallengren.com/) |

**Practice:** use the full recovery model, and schedule full and log backups. Drop a table, and restore the database to just before the mistake.

**You are done when** the table is back, and you can explain why the log keeps growing when nobody backs it up.

## Stage 5: Performance and availability

An availability group is not a backup: a wrong `DELETE` reaches every replica. You need both.

| Topic | What to learn | Resource |
|---|---|---|
| Plans and indexes | Read execution plans, design indexes | [Execution plans](https://learn.microsoft.com/en-us/sql/relational-databases/performance/execution-plans), [Index design](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-index-design-guide) |
| Query history | Find queries that became slower | [Query Store](https://learn.microsoft.com/en-us/sql/relational-databases/performance/monitoring-performance-by-using-the-query-store) |
| Tracing | Record events with little load | [Extended Events](https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/extended-events) |
| High availability | Keep copies on other servers, and fail over | [Availability groups](https://learn.microsoft.com/en-us/sql/database-engine/availability-groups/windows/overview-of-always-on-availability-groups-sql-server), [On Linux](https://learn.microsoft.com/en-us/sql/linux/sql-server-linux-availability-group-overview) |
| Upgrades | Plan and test a new version | [Upgrade SQL Server](https://learn.microsoft.com/en-us/sql/database-engine/install-windows/upgrade-sql-server) |

**Practice:** find a slow query with Query Store, and improve it. Then build an availability group on test servers, and fail over while a script is writing.

**You are done when** you can show the improvement, and say how long the failover took and whether any data was lost.

## Final project

Build a small production-like system, and present it to the team:

- An instance with separate application and read-only logins
- Scheduled full and log backups, and a successful restore test
- Regular integrity checks
- Query Store turned on, with one problem found and fixed

Your mentor then causes a fault without warning. Find it, fix it, and write down what happened.

## Evidence of completion

Keep your work in a Git repository, **without passwords or keys**. Copy this checklist there, and let your mentor tick each item:

- [ ] Stage 1: a running instance with data
- [ ] Stage 2: a blocking session explained
- [ ] Stage 3: two limited logins, and `sa` disabled
- [ ] Stage 4: a point-in-time restore
- [ ] Stage 5: a tuned query, and a timed failover
- [ ] Final project: presented, and the fault resolved

## Next steps

- Migrate a database to PostgreSQL with [pgloader](https://pgloader.readthedocs.io/en/latest/)
- Learn how Windows failover clustering works, if you support Windows servers
