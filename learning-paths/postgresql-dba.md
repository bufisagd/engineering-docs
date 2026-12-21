---
description: A step-by-step path from Linux basics to running highly available PostgreSQL 18 as a DBA.
owner: Claude
status: draft
level: beginner
topics: [postgresql, rhel]
last_reviewed:
---

# PostgreSQL DBA learning path

This path takes you from installing Linux to running PostgreSQL in production. Work through the stages in order. In each one, read a little, practice on your own virtual machine (VM), and then show your mentor the result.

## Who this is for

New database engineers, system administrators, and developers who want to become a PostgreSQL DBA.

## Prerequisites

- A computer that can run three small VMs at once (16 GB of RAM is comfortable)
- Basic computer skills. You do not need to know Linux, SQL, or PostgreSQL.
- A mentor who reviews your work at the end of each stage

## What you will be able to do

- Install, configure, secure, and upgrade PostgreSQL
- Back up a database, and prove that you can restore it
- Find and fix slow queries, locks, and bloat
- Build a cluster that survives the loss of a server
- Migrate databases between servers and from other platforms

## The stages

| Stage | Focus | Level |
|---|---|---|
| [1](#stage-1-linux-and-installation) | Linux and installation | Beginner |
| [2](#stage-2-postgresql-basics) | PostgreSQL basics | Beginner |
| [3](#stage-3-how-postgresql-works) | How PostgreSQL works | Intermediate |
| [4](#stage-4-security) | Security | Intermediate |
| [5](#stage-5-performance-and-troubleshooting) | Performance and troubleshooting | Intermediate |
| [6](#stage-6-database-programming-and-extensions) | Database programming and extensions | Intermediate |
| [7](#stage-7-backup-and-high-availability) | Backup and high availability | Advanced |
| [8](#stage-8-upgrades-migration-and-cloud) | Upgrades, migration, and cloud | Advanced |

> **Practice only on your own VMs**, never on shared or production servers. Take a VM snapshot before each stage, so that you can start again.

## Stage 1: Linux and installation

| Topic | What to learn | Resource |
|---|---|---|
| Rocky Linux | Install it on a VM | [Install Rocky Linux](../knowledge/tutorials/postgresql/install-rocky-linux.md), [Log in with an SSH key](../knowledge/how-to/postgresql/log-in-with-an-ssh-key.md), [Rocky Linux installation](https://docs.rockylinux.org/guides/installation/) |
| Basic commands | Files (`ls`, `cp`, `less`, `grep`), permissions (`chmod`, `chown`), packages (`dnf`), services (`systemctl`), logs (`journalctl`), disks (`df`, `du`), network (`ip`, `ss`), remote access (`ssh`) | [How Linux runs PostgreSQL](../knowledge/explanations/postgresql/how-linux-runs-postgresql.md), [Linux commands](../knowledge/references/postgresql/linux-commands.md), [Find what uses disk space](../knowledge/how-to/postgresql/find-what-uses-disk-space.md), [The Linux Command Line](https://linuxcommand.org/tlcl.php) (free book) |
| Bash scripting | Variables, conditions, loops, exit codes, `cron` | [Bash scripting](../knowledge/references/postgresql/bash-scripting.md), [Schedule a script with cron](../knowledge/how-to/postgresql/schedule-a-script-with-cron.md), same book, part 4 |
| PostgreSQL | Install it and connect | [Set up PostgreSQL on RHEL](../knowledge/tutorials/postgresql/setup-on-rhel.md) (also works on Rocky Linux), [psql commands](../knowledge/references/postgresql/psql-commands.md) |

**Tutorials:** [Stage 1 tutorials](../knowledge/tutorials/postgresql/README.md#stage-1-linux-and-installation) teach each topic step by step.

**Practice:** write a Bash script that reports disk usage and whether PostgreSQL is running. Run it every hour with `cron`.

**You are done when** PostgreSQL starts by itself after a reboot, and you can explain every line of your script.

## Stage 2: PostgreSQL basics

| Topic | What to learn | Resource |
|---|---|---|
| Architecture | The main parts, and what happens when you read or write | [Architecture overview](../knowledge/explanations/postgresql/architecture.md), [Essential terms](../knowledge/references/postgresql/terms.md) |
| Objects | Databases, schemas, tables, constraints, views, sequences, indexes | [Database objects](../knowledge/explanations/postgresql/database-objects.md), [SQL statements](../knowledge/references/postgresql/sql-statements.md), [Data definition](https://www.postgresql.org/docs/18/ddl.html) |
| Queries | `SELECT`, joins, aggregates, subqueries, changing data | [How PostgreSQL evaluates a query](../knowledge/explanations/postgresql/how-a-query-is-evaluated.md), [SQL statements](../knowledge/references/postgresql/sql-statements.md), [PostgreSQL Exercises](https://pgexercises.com/) |
| Functions and operators | Text, date, number, and JSON functions | [Functions and operators reference](../knowledge/references/postgresql/functions-and-operators.md), [PostgreSQL documentation](https://www.postgresql.org/docs/18/functions.html) |
| Roles and access | Roles, `GRANT`, `pg_hba.conf` | [Roles and access](../knowledge/explanations/postgresql/roles-and-access.md), [Create a read-only role](../knowledge/how-to/postgresql/create-a-read-only-role.md), [Allow a client to connect](../knowledge/how-to/postgresql/allow-a-client-to-connect.md), [Privileges and authentication](../knowledge/references/postgresql/privileges-and-authentication.md), [Database roles](https://www.postgresql.org/docs/18/user-manag.html), [Client authentication](https://www.postgresql.org/docs/18/client-authentication.html) |
| Logical backup | `pg_dump`, `pg_restore` | [Logical backups](../knowledge/explanations/postgresql/logical-backups.md), [Back up and restore one database](../knowledge/how-to/postgresql/back-up-and-restore-one-database.md), [Backup commands](../knowledge/references/postgresql/backup-commands.md), [SQL dump](https://www.postgresql.org/docs/18/backup-dump.html) |

**Tutorials:** [Stage 2 tutorials](../knowledge/tutorials/postgresql/README.md#stage-2-postgresql-basics) teach each topic except architecture step by step.

**Practice:** complete the basic, joins, and aggregates sections of PostgreSQL Exercises. Then dump your database, restore it under a new name, and compare the row counts.

**You are done when** you can restore a dump without help, and create a role that can read a table but not change it.

## Stage 3: How PostgreSQL works

| Topic | What to learn | Resource |
|---|---|---|
| ACID | How PostgreSQL keeps transactions safe: atomicity, consistency, isolation, durability | [Transactions and isolation](../knowledge/explanations/postgresql/transactions-and-isolation.md), [Transaction isolation](https://www.postgresql.org/docs/18/transaction-iso.html), [WAL and checkpoints](../knowledge/explanations/postgresql/wal-and-checkpoints.md) |
| MVCC | Row versions and snapshots | [Row versions and vacuum](../knowledge/explanations/postgresql/mvcc-and-vacuum.md) |
| Locks | Who blocks whom, and deadlocks | [Locks](../knowledge/explanations/postgresql/locks.md), [Lock modes](../knowledge/references/postgresql/lock-modes.md), [Resolve blocking sessions](../knowledge/how-to/postgresql/resolve-blocking-sessions.md) |
| Routine maintenance | `VACUUM`, `ANALYZE`, `REINDEX`, autovacuum | [Check routine maintenance](../knowledge/how-to/postgresql/check-routine-maintenance.md), [Routine maintenance](https://www.postgresql.org/docs/18/maintenance.html) |
| `postgresql.conf` | Main settings, and reload versus restart | [Processes and memory](../knowledge/explanations/postgresql/processes-and-memory.md), [Operations reference](../knowledge/references/postgresql/operations-reference.md) |

**Tutorials:** [Stage 3 tutorials](../knowledge/tutorials/postgresql/README.md#stage-3-how-postgresql-works) teach each topic step by step.

**Practice:** do the exercises of all five tutorials. Then show a colleague, on your own server, how a table grows and how a lock queue forms.

**You are done when** you can explain, with a demonstration, why a table grows after many updates and what one forgotten transaction does to vacuum.

**Course:** EDB Essentials fits well here. See [Courses and books](#courses-and-books).

## Stage 4: Security

| Topic | What to learn | Resource |
|---|---|---|
| Hardening | Least privilege, strict `pg_hba.conf`, firewall, logging, regular updates | [How a server is protected](../knowledge/explanations/postgresql/security-layers.md), [Harden a server](../knowledge/how-to/postgresql/harden-a-server.md), [CIS PostgreSQL Benchmark](https://www.cisecurity.org/benchmark/postgresql) |
| TLS (SSL) | Create certificates with `openssl`, and require encrypted connections | [Require encrypted connections](../knowledge/how-to/postgresql/require-encrypted-connections.md), [Security settings](../knowledge/references/postgresql/security-settings.md), [Secure connections with SSL](https://www.postgresql.org/docs/18/ssl-tcp.html) |
| Passwords and encryption | SCRAM passwords, and column encryption with `pgcrypto` | [Replace MD5 passwords](../knowledge/how-to/postgresql/replace-md5-passwords.md), [Encryption options](https://www.postgresql.org/docs/18/encryption-options.html), [pgcrypto](https://www.postgresql.org/docs/18/pgcrypto.html) |
| Tunneling | Reach a private database through SSH | [SSH tunnels](https://www.postgresql.org/docs/18/ssh-tunnels.html) |

**Tutorials:** [Stage 4 tutorials](../knowledge/tutorials/postgresql/README.md#stage-4-security) teach each topic except hardening step by step.

**Practice:** set up TLS with your own certificate, and reject connections without it. Then connect through an SSH tunnel.

**You are done when** `pg_stat_ssl` shows that your connection is encrypted, an unencrypted one is refused, and your mentor finds no unnecessary access in `pg_hba.conf`.

## Stage 5: Performance and troubleshooting

| Topic | What to learn | Resource |
|---|---|---|
| Query optimization | Read `EXPLAIN ANALYZE`, choose indexes | [Using EXPLAIN](https://www.postgresql.org/docs/18/using-explain.html), [Use The Index, Luke](https://use-the-index-luke.com/) |
| Finding slow queries | `pg_stat_statements`, `auto_explain`, pgBadger | [pg_stat_statements](https://www.postgresql.org/docs/18/pgstatstatements.html), [auto_explain](https://www.postgresql.org/docs/18/auto-explain.html), [pgBadger](https://github.com/darold/pgbadger) |
| System tools | CPU, memory, and disk with `top` and `sar` | [sysstat](https://github.com/sysstat/sysstat) |
| Memory | `shared_buffers`, `work_mem`, and warming the cache with `pg_prewarm` | [Size memory and connections](../knowledge/how-to/postgresql/size-memory-and-connections.md), [Enable huge pages](../knowledge/how-to/postgresql/enable-huge-pages.md), [Asynchronous I/O](../knowledge/explanations/postgresql/asynchronous-io.md), [pg_prewarm](https://www.postgresql.org/docs/18/pgprewarm.html) |
| Connection pooling | Why and how to use PgBouncer | [PgBouncer](https://www.pgbouncer.org/) |
| Bloat | Estimate it, then remove it with `pg_repack` | [Control table bloat](../knowledge/how-to/postgresql/control-table-bloat.md), [Tune autovacuum](../knowledge/how-to/postgresql/tune-autovacuum.md), [Reclaim table space](../knowledge/how-to/postgresql/reclaim-table-space.md), [Storage internals](../knowledge/explanations/postgresql/storage-internals.md), [Internals reference](../knowledge/references/postgresql/internals-reference.md), [Bloat estimation queries](https://github.com/ioguix/pgsql-bloat-estimation), [pg_repack](https://github.com/reorg/pg_repack) |

**Practice:** generate load with `pgbench`. Find the slowest query with pgBadger, improve it, and measure the difference.

**You are done when** you can show a query plan before and after your change, and explain why it is faster.

## Stage 6: Database programming and extensions

You do not need to be an expert here, but you should be able to support developers who use these features.

| Topic | What to learn | Resource |
|---|---|---|
| PL/pgSQL, functions, triggers | Write a function, and run it from a trigger | [PL/pgSQL](https://www.postgresql.org/docs/18/plpgsql.html), [Triggers](https://www.postgresql.org/docs/18/triggers.html) |
| Partitioning | Split a large table, and automate it with `pg_partman` | [Table partitioning](https://www.postgresql.org/docs/18/ddl-partitioning.html), [pg_partman](https://github.com/pgpartman/pg_partman) |
| Full text search | Search in text with an index | [Full text search](https://www.postgresql.org/docs/18/textsearch.html) |
| Foreign data wrappers (FDW) | Query a table on another server | [postgres_fdw](https://www.postgresql.org/docs/18/postgres-fdw.html) |
| PostGIS | Query locations and distances | [Introduction to PostGIS](https://postgis.net/workshops/postgis-intro/) |

**Practice:** create a trigger that records every change to a table in an audit table. Partition the audit table by month with `pg_partman`.

**You are done when** old partitions are removed automatically, and a plan shows that a query for one month reads only one partition.

## Stage 7: Backup and high availability

| Topic | What to learn | Resource |
|---|---|---|
| WAL and WAL archiving | Why WAL makes recovery and replication possible | [WAL and checkpoints](../knowledge/explanations/postgresql/wal-and-checkpoints.md), [Continuous archiving](https://www.postgresql.org/docs/18/continuous-archiving.html) |
| Physical backup | Point-in-time recovery (PITR), for example with pgBackRest | [pgBackRest](https://pgbackrest.org/) |
| Streaming replication and slots | Build a standby, and know the risk of abandoned slots | [Set up a streaming standby](../knowledge/how-to/postgresql/set-up-streaming-standby.md), [Diagnose WAL growth](../knowledge/how-to/postgresql/diagnose-wal-growth.md), [Tune WAL size](../knowledge/how-to/postgresql/tune-wal-size.md) |
| Logical replication | Copy selected tables to another server | [Logical replication](https://www.postgresql.org/docs/18/logical-replication.html) |
| Automatic failover | Patroni with etcd | [Patroni](https://patroni.readthedocs.io/en/latest/), [etcd](https://etcd.io/docs/) |
| Automation | Install your servers with Ansible (shared with system administrators) | [Getting started with Ansible](https://docs.ansible.com/projects/ansible/latest/getting_started/index.html) |

**Practice:** do these in order.

1. Drop a table on purpose, and recover it with PITR to just before the mistake.
2. Build a standby by hand, then promote it.
3. Build a three-node Patroni cluster, and turn off the primary while `pgbench` is running.

**You are done when** your cluster fails over without your help, and you can say how long it took and whether any data was lost.

**Course:** EDB Advanced fits well here. See [Courses and books](#courses-and-books).

## Stage 8: Upgrades, migration, and cloud

| Topic | What to learn | Resource |
|---|---|---|
| Upgrade | Minor versus major versions, `pg_upgrade` | [Upgrading a cluster](https://www.postgresql.org/docs/18/upgrading.html), [pg_upgrade](https://www.postgresql.org/docs/18/pgupgrade.html) |
| Server migration | Move a database to another server with dump and restore, or with replication for less downtime | [Logical replication](https://www.postgresql.org/docs/18/logical-replication.html) |
| Platform migration | Move from SQL Server, MySQL, or SQLite: data types, SQL differences, checking the result | [pgloader](https://pgloader.readthedocs.io/en/latest/), [Converting to PostgreSQL](https://wiki.postgresql.org/wiki/Converting_from_other_Databases_to_PostgreSQL) |
| Managed services | What the provider does for you, and what you can no longer do, such as using a superuser | [Cloud SQL](https://docs.cloud.google.com/sql/docs/postgres), [Amazon RDS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_PostgreSQL.html) |

**Practice:** upgrade a test cluster from version 17 to 18 with `pg_upgrade`. Then migrate a sample MySQL or SQLite database to PostgreSQL.

**You are done when** you have written a migration plan with steps, checks, expected downtime, and a way back, and have rehearsed it once.

> Managed services cost money. Ask before you create anything, and delete it afterwards.

## Final project

Build a small production-like system, and present it to the team:

- A three-node Patroni cluster behind PgBouncer, with TLS
- Automated backups, and a successful restore test
- Monitoring of slow queries, replication lag, and disk space
- A procedure for failover and one for restore, with the sections required in [`runbook/procedures/`](../runbook/procedures/README.md). Keep them with your own notes, because only approved procedures belong in that directory.

Your mentor then causes a fault without warning. Find it, fix it, and write down what happened.

## Evidence of completion

Keep your scripts, configuration, and notes in a Git repository, **without passwords or keys**. Copy this checklist there, and let your mentor tick each item:

- [ ] Stage 1: the script and a reboot test
- [ ] Stage 2: a restored dump, and a read-only role
- [ ] Stage 3: a demonstration of MVCC and vacuum
- [ ] Stage 4: encrypted connections only
- [ ] Stage 5: a query measured before and after
- [ ] Stage 6: a partitioned audit table
- [ ] Stage 7: a PITR and an automatic failover
- [ ] Stage 8: an upgrade and a rehearsed migration plan
- [ ] Final project: presented, and the fault resolved

## Courses and books

These support the path, but are not required to finish it.

| Resource | When |
|---|---|
| EDB Essentials for PostgreSQL ([EDB training](https://www.enterprisedb.com/training)) | During stage 3 |
| EDB Advanced for PostgreSQL (same site) | During stage 7 |
| Book: *PostgreSQL High Performance* | During stage 5 |
| Book: *PostgreSQL Administration Cookbook* | From stage 3, as a reference |

Choose the newest edition of each book. Settings and tools change between PostgreSQL versions, so check older advice against the [official documentation](https://www.postgresql.org/docs/18/).

## Next steps

- Join the on-call rotation together with an experienced DBA
- Improve a document in [`knowledge/`](../knowledge/README.md), or write a missing one
- Choose a [specialization](README.md#specializations), or a [domain](README.md#domains) that your team supports
- Learn another way to run PostgreSQL: [CloudNativePG](cloudnativepg.md), [Neon](neon.md), or [Supabase](supabase.md)
- Learn a cloud platform: [Google Cloud](gcp-foundations.md), [AWS](aws-foundations.md), or [Alibaba Cloud](alibaba-cloud-foundations.md)
