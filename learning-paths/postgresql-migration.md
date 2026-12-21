---
description: A specialization path for upgrading PostgreSQL to version 18, moving it, and migrating from other databases with little downtime.
owner: Claude
status: draft
level: intermediate
topics: [postgresql, migration]
last_reviewed:
---

# PostgreSQL migration and upgrade specialization

This path teaches you to move a database without losing data: to a new version, a new server, or from another database system. Every migration has the same parts: assess, copy, check, switch over, and be able to go back.

## Who this is for

DBAs who plan upgrades, move systems to the cloud, or replace other databases.

## Prerequisites

- Stages 1 to 8 of the [PostgreSQL DBA learning path](postgresql-dba.md), or equal experience
- Basic knowledge of the source database, for example from the [MySQL](mysql.md), [Oracle](oracle-database.md), or [SQL Server](sql-server.md) path
- A mentor who reviews your work at the end of each stage

## What you will be able to do

- Assess a database, and estimate the work
- Upgrade a major version with a tested way back
- Move a database with a few minutes of downtime
- Convert a schema and its code to PostgreSQL
- Prove that the data arrived complete

## The stages

| Stage | Focus | Level |
|---|---|---|
| [1](#stage-1-assess-and-plan) | Assess and plan | Intermediate |
| [2](#stage-2-major-version-upgrades) | Major version upgrades | Intermediate |
| [3](#stage-3-moves-with-little-downtime) | Moves with little downtime | Advanced |
| [4](#stage-4-from-other-databases) | From other databases | Advanced |
| [5](#stage-5-checks-and-switchover) | Checks and switchover | Advanced |

> **Practice only on copies.** Use invented or masked data, because test systems are often less protected.

## Stage 1: Assess and plan

| Topic | What to learn | Resource |
|---|---|---|
| Support | Which versions still get fixes | [Versioning policy](https://www.postgresql.org/support/versioning/) |
| Methods | Dump and restore, `pg_upgrade`, or replication | [Upgrading a cluster](https://www.postgresql.org/docs/18/upgrading.html) |
| Release notes | What can break your application | [Release notes for 18](https://www.postgresql.org/docs/18/release-18.html) |
| Inventory | Size, extensions, jobs, users, and every application that connects | [Monitoring statistics](https://www.postgresql.org/docs/18/monitoring-stats.html) |

**Practice:** assess one real database. Write two pages: inventory, risks, method, expected downtime, and who must agree.

**You are done when** you found at least one dependency that nobody had mentioned, or can show how you looked.

## Stage 2: Major version upgrades

| Topic | What to learn | Resource |
|---|---|---|
| pg_upgrade | Check mode, and copy, link, clone, or swap | [pg_upgrade](https://www.postgresql.org/docs/18/pgupgrade.html) |
| The way back | With `--link`, the old cluster is unusable once the new one has started. With `--swap`, it is unusable as soon as the file transfer begins. | [pg_upgrade](https://www.postgresql.org/docs/18/pgupgrade.html) |
| Statistics | Version 18 keeps most of them. Create the rest after the upgrade. | [vacuumdb](https://www.postgresql.org/docs/18/app-vacuumdb.html) |
| Extensions | Check that each one supports the new version | [Upgrading a cluster](https://www.postgresql.org/docs/18/upgrading.html) |

**Practice:** upgrade a test cluster from 17 to 18 with copy mode, then with link mode. Include one standby and one extension.

**You are done when** you can compare the downtime of both, and you have gone back once from a failed upgrade.

## Stage 3: Moves with little downtime

| Topic | What to learn | Resource |
|---|---|---|
| Logical replication | Copy the data, and keep it up to date | [Logical replication](https://www.postgresql.org/docs/18/logical-replication.html), [Upgrade with logical replication](https://www.postgresql.org/docs/18/logical-replication-upgrade.html) |
| Limits | Version 18 does not copy sequence values or schema changes. You must do that yourself. | [Restrictions](https://www.postgresql.org/docs/18/logical-replication-restrictions.html) |
| From a standby | Turn a physical standby into a logical copy, which is faster for large databases | [pg_createsubscriber](https://www.postgresql.org/docs/18/app-pgcreatesubscriber.html) |
| Faster copies | Copy many tables at the same time | [pgcopydb](https://pgcopydb.readthedocs.io/en/latest/) |
| Text sorting | A new operating system can sort text differently, and damage indexes without a warning | [Locale data changes](https://wiki.postgresql.org/wiki/Locale_data_changes) |

**Practice:** move a database to a new server while `pgbench` is writing. Set the sequences, check the data, and switch over.

**You are done when** writes stopped for less than five minutes, and no new row failed because of a sequence.

## Stage 4: From other databases

Moving the data is the easy part. Most of the time goes into code, queries, and testing.

| Topic | What to learn | Resource |
|---|---|---|
| Differences | Types, empty strings, upper and lower case, dates | [Converting to PostgreSQL](https://wiki.postgresql.org/wiki/Converting_from_other_Databases_to_PostgreSQL) |
| Oracle | Assess the effort, then convert schema and code | [ora2pg](https://ora2pg.darold.net/) |
| MySQL and SQL Server | Copy schema and data in one step | [pgloader](https://pgloader.readthedocs.io/en/latest/) |
| Change data capture | Keep both systems up to date during a long migration | [Debezium](https://debezium.io/documentation/reference/stable/) |

**Practice:** migrate a sample database with at least one stored procedure. List everything the tool did not convert correctly.

**You are done when** the application's most important queries return the same results on both systems.

## Stage 5: Checks and switchover

| Topic | What to learn | Resource |
|---|---|---|
| Checks | Compare row counts, totals, and samples. Row counts alone are not enough. | [Aggregate functions](https://www.postgresql.org/docs/18/functions-aggregate.html) |
| Rehearsal | Run the whole plan on a full-size copy, and time each step | [Upgrading a cluster](https://www.postgresql.org/docs/18/upgrading.html) |
| Switchover | A written order of steps, a moment to decide, and a last point to go back | [Managing incidents](https://sre.google/sre-book/managing-incidents/) |
| Afterwards | Watch response times, and keep the old system until everyone agrees | [pg_stat_statements](https://www.postgresql.org/docs/18/pgstatstatements.html) |

**Practice:** write a switchover plan with a time for each step. Rehearse it twice. The second time, your mentor stops you halfway, and you must go back.

**You are done when** you went back without losing data, and the second rehearsal kept to the planned time.

## Final project

Build a small production-like system, and present it to the team:

- A migration of a test system, from assessment to switchover
- Automatic checks that compare the old and the new data
- A rehearsed plan, with a decision point and a way back
- A project record based on the [project template](../templates/project.md), with decisions and lessons

Your mentor then changes or removes a few rows in the copy without telling you. Your checks must find every difference.

## Evidence of completion

Keep your work in a Git repository, **without passwords or keys**. Copy this checklist there, and let your mentor tick each item:

- [ ] Stage 1: an assessment of two pages
- [ ] Stage 2: two upgrade methods compared, and one way back
- [ ] Stage 3: a move with less than five minutes without writes
- [ ] Stage 4: a converted database, and a list of problems
- [ ] Stage 5: a rehearsal, and a return halfway
- [ ] Final project: presented, and every difference found

## Next steps

- Combine with a cloud path: [AWS](aws-database-engineer.md), [Google Cloud](gcp-database-engineer.md), or [Alibaba Cloud](alibaba-cloud-database-engineer.md). Many migrations go there.
- Learn more about switching over safely in the [high availability](postgresql-high-availability.md) path
