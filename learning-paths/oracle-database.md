---
description: A step-by-step path from a first Oracle AI Database 26ai Free instance to backup, tuning, and Data Guard.
owner: Claude
status: draft
level: beginner
topics: [oracle]
last_reviewed:
---

# Oracle Database learning path

This path teaches you to run Oracle Database. It uses Oracle AI Database 26ai, because a free edition is available for practice. Many production systems still run version 19c, so check that each feature exists in the version you support.

## Who this is for

Database engineers who will look after Oracle databases, or migrate away from them.

## Prerequisites

- Stages 1 and 2 of the [PostgreSQL DBA learning path](postgresql-dba.md), or equal experience with Linux and SQL
- Docker or a Linux VM
- A mentor who reviews your work at the end of each stage

## What you will be able to do

- Explain instances, containers, tablespaces, and redo
- Manage users and storage
- Back up and recover with RMAN
- Find slow SQL without breaking the license
- Explain how Data Guard and RAC protect a system

## The stages

| Stage | Focus | Level |
|---|---|---|
| [1](#stage-1-first-steps) | First steps | Beginner |
| [2](#stage-2-how-oracle-works) | How Oracle works | Intermediate |
| [3](#stage-3-users-security-and-plsql) | Users, security, and PL/SQL | Intermediate |
| [4](#stage-4-backup-and-performance) | Backup and performance | Intermediate |
| [5](#stage-5-high-availability-and-upgrades) | High availability and upgrades | Advanced |

> **Practice only on your own computer or VMs**, with invented data, never on shared or production servers. The [Free edition](https://www.oracle.com/database/free/) is limited to 2 CPU threads, 2 GB of memory, and 12 GB of data.

## Stage 1: First steps

| Topic | What to learn | Resource |
|---|---|---|
| Installation | Start the Free edition in a container or on Linux | [Get started](https://www.oracle.com/database/free/get-started/) |
| Concepts | What an instance and a database are | [Introduction to Oracle Database](https://docs.oracle.com/en/database/oracle/oracle-database/26/cncpt/introduction-to-oracle-database.html) |
| SQL | How Oracle SQL differs. For example, an empty string is `NULL`. | [SQL language reference](https://docs.oracle.com/en/database/oracle/oracle-database/26/sqlrf/) |
| Licensing | Which features cost extra | [Licensing manual](https://docs.oracle.com/en/database/oracle/oracle-database/26/dblic/) |

**Tutorials:** [Stage 1 tutorials](../knowledge/tutorials/oracle/README.md#stage-1-first-steps) teach each topic step by step.

**Practice:** start the database, connect with `sqlplus` or SQLcl, and create a user with two tables.

**You are done when** you can connect to the right pluggable database, and explain how it differs from the container database.

## Stage 2: How Oracle works

| Topic | What to learn | Resource |
|---|---|---|
| Architecture | Memory (SGA and PGA), background processes, data files | [Database concepts](https://docs.oracle.com/en/database/oracle/oracle-database/26/cncpt/) |
| Multitenant | One container database (CDB) holds many pluggable databases (PDBs) | [Multitenant guide](https://docs.oracle.com/en/database/oracle/oracle-database/26/multi/) |
| Redo and undo | How changes are protected, and how readers see old data | [Database concepts](https://docs.oracle.com/en/database/oracle/oracle-database/26/cncpt/) |
| Administration | Startup, parameters, tablespaces | [Administrator's guide](https://docs.oracle.com/en/database/oracle/oracle-database/26/admin/) |

**Practice:** create a PDB, add a tablespace, and fill it until an insert fails. Then fix it without a restart.

**You are done when** you can draw what happens between `COMMIT` and the data reaching the data file.

## Stage 3: Users, security, and PL/SQL

| Topic | What to learn | Resource |
|---|---|---|
| Access | Users, roles, privileges, profiles | [Security guide](https://docs.oracle.com/en/database/oracle/oracle-database/26/dbseg/) |
| Auditing | Record who did what | [Security guide](https://docs.oracle.com/en/database/oracle/oracle-database/26/dbseg/) |
| PL/SQL | Read and test procedures and packages. You do not need to be an expert. | [PL/SQL reference](https://docs.oracle.com/en/database/oracle/oracle-database/26/lnpls/) |

**Practice:** create an application owner, a read-write user, and a read-only user. Audit every delete on one table.

**You are done when** the read-only user cannot change data, and the audit trail shows who deleted a row.

## Stage 4: Backup and performance

**Check the license before you open a performance report.** AWR, ASH, and the tuning advisors need paid packs, and Oracle records their use.

| Topic | What to learn | Resource |
|---|---|---|
| Backup | Back up and recover with RMAN, in `ARCHIVELOG` mode | [Backup and recovery guide](https://docs.oracle.com/en/database/oracle/oracle-database/26/bradv/) |
| Data Pump | Move data between databases | [Utilities](https://docs.oracle.com/en/database/oracle/oracle-database/26/sutil/) |
| SQL tuning | Execution plans, statistics, indexes | [SQL tuning guide](https://docs.oracle.com/en/database/oracle/oracle-database/26/tgsql/) |
| Instance tuning | Wait events, and what the database is busy with | [Performance tuning guide](https://docs.oracle.com/en/database/oracle/oracle-database/26/tgdba/) |

**Practice:** turn on `ARCHIVELOG` mode and take a backup. Drop a table with `PURGE`, and recover it to just before the mistake. Then improve one slow query.

**You are done when** the table is back, and you can show the query plan before and after your change.

## Stage 5: High availability and upgrades

The Free edition cannot do everything here. Ask your mentor for a licensed test system, or do this stage as reading and discussion.

| Topic | What to learn | Resource |
|---|---|---|
| Overview | Which feature protects against which failure | [High availability overview](https://docs.oracle.com/en/database/oracle/oracle-database/26/haovw/) |
| Data Guard | A standby database, switchover, and failover | [Data Guard](https://docs.oracle.com/en/database/oracle/oracle-database/26/sbydb/) |
| RAC | Several servers that share one database | [RAC guide](https://docs.oracle.com/en/database/oracle/oracle-database/26/racad/) |
| Upgrades | Paths, tools, and testing | [Upgrade guide](https://docs.oracle.com/en/database/oracle/oracle-database/26/upgrd/) |

**Practice:** on a licensed test system, build a standby and do a switchover. Without one, write the steps as a plan and review it with your mentor.

**You are done when** you can explain when to use Data Guard, when to use RAC, and why neither replaces a backup.

## Final project

Build a small production-like system, and present it to the team:

- A database with separate owner, read-write, and read-only users
- Scheduled RMAN backups, and a successful restore test
- A list of the licensed features in use, and how you checked
- A plan to upgrade from 19c, or to migrate to PostgreSQL

Your mentor then causes a fault without warning. Find it, fix it, and write down what happened.

## Evidence of completion

Keep your work in a Git repository, **without passwords or keys**. Copy this checklist there, and let your mentor tick each item:

- [ ] Stage 1: a connection, and two tables
- [ ] Stage 2: a full tablespace repaired
- [ ] Stage 3: three users, and an audit record
- [ ] Stage 4: a recovered table, and a tuned query
- [ ] Stage 5: a switchover, or a reviewed plan
- [ ] Final project: presented, and the fault resolved

## Next steps

- Migrate to PostgreSQL with [ora2pg](https://ora2pg.darold.net/)
- Learn more PL/SQL, if you support developers
