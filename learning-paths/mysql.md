---
description: A step-by-step path from installing MySQL 9.7 to running it with backups and automatic failover.
owner: Claude
status: draft
level: beginner
topics: [mysql]
last_reviewed:
---

# MySQL learning path

This path teaches you to install, protect, tune, and replicate MySQL. It uses version 9.7, a long-term support (LTS) release. Many systems still run older versions, so always check the version before you follow advice.

## Who this is for

Database engineers who will look after MySQL servers.

## Prerequisites

- Stages 1 and 2 of the [PostgreSQL DBA learning path](postgresql-dba.md), or equal experience with Linux and SQL
- A computer that can run three small VMs or containers
- A mentor who reviews your work at the end of each stage

## What you will be able to do

- Install and secure a MySQL server
- Explain how InnoDB stores data and handles transactions
- Find and fix slow queries
- Restore a database to a chosen point in time
- Build a cluster that survives the loss of a server

## The stages

| Stage | Focus | Level |
|---|---|---|
| [1](#stage-1-first-steps) | First steps | Beginner |
| [2](#stage-2-how-mysql-works) | How MySQL works | Intermediate |
| [3](#stage-3-security) | Security | Intermediate |
| [4](#stage-4-performance) | Performance | Intermediate |
| [5](#stage-5-backup-availability-and-upgrades) | Backup, availability, and upgrades | Advanced |

> **Practice only on your own computer or VMs**, with invented data, never on shared or production servers.

## Stage 1: First steps

| Topic | What to learn | Resource |
|---|---|---|
| Installation | Install the server, and secure it | [Installing MySQL](https://dev.mysql.com/doc/refman/9.7/en/installing.html) |
| Tutorial | Connect, create tables, and run queries | [MySQL tutorial](https://dev.mysql.com/doc/refman/9.7/en/tutorial.html) |
| Releases | The difference between LTS and innovation releases | [Innovation and LTS](https://dev.mysql.com/doc/refman/9.7/en/mysql-releases.html) |

**Practice:** install MySQL, create a small shop database, and load some data. If you know PostgreSQL, list five differences you notice.

**You are done when** MySQL starts by itself after a reboot, and you can explain why production systems usually run an LTS release.

## Stage 2: How MySQL works

| Topic | What to learn | Resource |
|---|---|---|
| InnoDB | The default storage engine: tables, buffer pool, redo and undo logs | [The InnoDB storage engine](https://dev.mysql.com/doc/refman/9.7/en/innodb-storage-engine.html) |
| Primary key | Rows are stored in primary key order, so the choice of key matters | [Clustered and secondary indexes](https://dev.mysql.com/doc/refman/9.7/en/innodb-index-types.html) |
| Transactions and locks | Isolation levels, row locks, deadlocks | [Locking and transactions](https://dev.mysql.com/doc/refman/9.7/en/innodb-locking-transaction-model.html) |
| Binary log | The record of changes, used for replication and recovery | [The binary log](https://dev.mysql.com/doc/refman/9.7/en/binary-log.html) |

**Practice:** open two sessions and cause a lock wait, then a deadlock. Find out which session blocked the other.

**You are done when** you can explain what each session saw, and why MySQL ended one of them.

## Stage 3: Security

| Topic | What to learn | Resource |
|---|---|---|
| Accounts | An account is a user name and a host. Give each one only the rights it needs. | [Access control](https://dev.mysql.com/doc/refman/9.7/en/access-control.html) |
| Encryption | Require TLS for connections | [Encrypted connections](https://dev.mysql.com/doc/refman/9.7/en/encrypted-connections.html) |
| Hardening | General security advice | [Security](https://dev.mysql.com/doc/refman/9.7/en/security.html) |

**Practice:** create a read-only account that works from one host only and requires TLS.

**You are done when** the account cannot change data, cannot connect from another host, and is refused without TLS.

## Stage 4: Performance

| Topic | What to learn | Resource |
|---|---|---|
| Plans and indexes | Read `EXPLAIN ANALYZE`, choose indexes | [Optimization](https://dev.mysql.com/doc/refman/9.7/en/optimization.html), [Use The Index, Luke](https://use-the-index-luke.com/) |
| Slow queries | Turn on and read the slow query log | [Slow query log](https://dev.mysql.com/doc/refman/9.7/en/slow-query-log.html) |
| Live view | See waits, locks, and the costliest queries | [sys schema](https://dev.mysql.com/doc/refman/9.7/en/sys-schema.html), [Performance Schema](https://dev.mysql.com/doc/refman/9.7/en/performance-schema.html) |

**Practice:** load a million rows, find the slowest query in the slow query log, and improve it.

**You are done when** you can show the plan and the time before and after your change.

## Stage 5: Backup, availability, and upgrades

A replica is not a backup: a wrong `DELETE` reaches it too. You need both.

| Topic | What to learn | Resource |
|---|---|---|
| Backup | Logical and physical backups, and recovery to a point in time | [Backup and recovery](https://dev.mysql.com/doc/refman/9.7/en/backup-and-recovery.html), [Percona XtraBackup](https://docs.percona.com/percona-xtrabackup/) |
| Replication | Build a replica, and watch its delay | [Replication](https://dev.mysql.com/doc/refman/9.7/en/replication.html) |
| Automatic failover | InnoDB Cluster: Group Replication, MySQL Shell, and MySQL Router | [InnoDB Cluster](https://dev.mysql.com/doc/refman/9.7/en/mysql-innodb-cluster-introduction.html) |
| Upgrades | Check first, then go from one LTS release to the next | [Upgrading MySQL](https://dev.mysql.com/doc/refman/9.7/en/upgrading.html) |

**Practice:** drop a table on purpose, and recover it from a backup and the binary log. Then build a three-server InnoDB Cluster, and stop the primary.

**You are done when** you can say how long the recovery and the failover took, and whether any data was lost.

## Final project

Build a small production-like system, and present it to the team:

- A three-server InnoDB Cluster behind MySQL Router, with TLS
- Automated backups, and a successful restore test
- Monitoring of slow queries, replication delay, and disk space

Your mentor then causes a fault without warning. Find it, fix it, and write down what happened.

## Evidence of completion

Keep your work in a Git repository, **without passwords or keys**. Copy this checklist there, and let your mentor tick each item:

- [ ] Stage 1: a running server, and a list of differences
- [ ] Stage 2: a deadlock explained
- [ ] Stage 3: a limited account that requires TLS
- [ ] Stage 4: a query measured before and after
- [ ] Stage 5: a point-in-time recovery, and a failover
- [ ] Final project: presented, and the fault resolved

## Next steps

- Move a MySQL database to PostgreSQL with [pgloader](https://pgloader.readthedocs.io/en/latest/)
- Run MySQL in the cloud: [AWS](aws-database-engineer.md), [Google Cloud](gcp-database-engineer.md), or [Alibaba Cloud](alibaba-cloud-database-engineer.md)
