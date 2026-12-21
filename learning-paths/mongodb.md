---
description: A step-by-step path from a first MongoDB document to running replica sets and sharded clusters.
owner: Claude
status: draft
level: beginner
topics: [mongodb]
last_reviewed:
---

# MongoDB learning path

MongoDB stores data as documents, which look like JSON. It suits data that is read and written together as one unit. If your data has many relationships and changing queries, a relational database is often simpler.

## Who this is for

Database engineers who know SQL and are new to document databases.

## Prerequisites

- Stage 1 of the [PostgreSQL DBA learning path](postgresql-dba.md), or equal experience with Linux
- Docker or VMs for three small servers
- A mentor who reviews your work at the end of each stage

## What you will be able to do

- Design documents from the way the application reads them
- Choose indexes, and read query plans
- Run a replica set, and explain its guarantees
- Secure, back up, and upgrade MongoDB
- Judge when sharding is worth it

## The stages

| Stage | Focus | Level |
|---|---|---|
| [1](#stage-1-first-steps) | First steps | Beginner |
| [2](#stage-2-data-modeling-and-indexes) | Data modeling and indexes | Intermediate |
| [3](#stage-3-replica-sets) | Replica sets | Intermediate |
| [4](#stage-4-security-and-backup) | Security and backup | Intermediate |
| [5](#stage-5-running-in-production) | Running in production | Advanced |

> **Practice only on your own computer or VMs**, with invented data, never on shared or production servers.

## Stage 1: First steps

| Topic | What to learn | Resource |
|---|---|---|
| Installation | Install MongoDB and the shell `mongosh` | [Installation](https://www.mongodb.com/docs/manual/installation/) |
| Basic operations | Create, read, update, and delete documents | [CRUD operations](https://www.mongodb.com/docs/manual/crud/) |
| Aggregation | Filter, group, and join in steps | [Aggregation](https://www.mongodb.com/docs/manual/aggregation/) |

**Practice:** load a set of orders and customers. Answer five questions about them, and write each one in SQL too.

**You are done when** you can translate a simple SQL query with `GROUP BY` into an aggregation.

## Stage 2: Data modeling and indexes

Start from the questions the application asks, not from the tables you would draw.

| Topic | What to learn | Resource |
|---|---|---|
| Modeling | Embed data that is read together. Use references for data that grows without limit. | [Data modeling](https://www.mongodb.com/docs/manual/data-modeling/) |
| Indexes | Compound indexes, and the order of their fields | [Indexes](https://www.mongodb.com/docs/manual/indexes/) |
| Plans | See whether a query used an index | [Explain results](https://www.mongodb.com/docs/manual/tutorial/analyze-query-plan/) |
| Storage | How WiredTiger uses memory and disk | [WiredTiger](https://www.mongodb.com/docs/manual/core/wiredtiger/) |

**Practice:** model a shop in two ways, embedded and with references. Add an index to the slowest query.

**You are done when** you can explain which model you prefer for which query, and show the plan before and after.

## Stage 3: Replica sets

| Topic | What to learn | Resource |
|---|---|---|
| Replication | One primary, several secondaries, and elections | [Replication](https://www.mongodb.com/docs/manual/replication/) |
| Safe writes | How many members must confirm a write | [Write concern](https://www.mongodb.com/docs/manual/reference/write-concern/) |
| Safe reads | Whether you may read data that could be rolled back | [Read concern](https://www.mongodb.com/docs/manual/reference/read-concern/) |
| Transactions | Changes to several documents at once, and their cost | [Transactions](https://www.mongodb.com/docs/manual/core/transactions/) |

**Practice:** build a replica set with three members, and stop the primary while a script is writing. Compare write concern `1` with `majority`.

**You are done when** you can say how long the election took, and which writes could be lost with each setting.

## Stage 4: Security and backup

| Topic | What to learn | Resource |
|---|---|---|
| Security | Turn on access control and TLS, and limit the network | [Security checklist](https://www.mongodb.com/docs/manual/administration/security-checklist/) |
| Backup | Compare `mongodump` with file system snapshots | [Backup methods](https://www.mongodb.com/docs/manual/core/backups/) |

**Practice:** turn on access control, and create an application user with rights on one database. Drop a collection, and restore it.

**You are done when** nobody can read data without logging in, and the collection is back.

## Stage 5: Running in production

| Topic | What to learn | Resource |
|---|---|---|
| Production notes | Operating system, storage, and memory settings | [Production notes](https://www.mongodb.com/docs/manual/administration/production-notes/) |
| Slow operations | Find them with the profiler | [Database profiler](https://www.mongodb.com/docs/manual/tutorial/manage-the-database-profiler/) |
| Sharding | Spread data over servers. The shard key decides whether it works. | [Sharding](https://www.mongodb.com/docs/manual/sharding/), [Shard keys](https://www.mongodb.com/docs/manual/core/sharding-shard-key/) |
| Upgrades | One member at a time, and one major version at a time | [Release notes](https://www.mongodb.com/docs/manual/release-notes/) |

**Practice:** upgrade a replica set to the next version while a script is writing. Then choose a shard key for the orders collection, and defend the choice.

**You are done when** the upgrade did not stop the application for longer than one election, and your mentor agrees with the key.

## Final project

Build a small production-like system, and present it to the team:

- A three-member replica set with access control and TLS
- A data model, with the queries it was designed for
- Scheduled backups, and a successful restore test
- Monitoring of replication lag, slow operations, and disk space

Your mentor then causes a fault without warning. Find it, fix it, and write down what happened.

## Evidence of completion

Keep your work in a Git repository, **without passwords or keys**. Copy this checklist there, and let your mentor tick each item:

- [ ] Stage 1: five questions answered
- [ ] Stage 2: two data models compared
- [ ] Stage 3: a timed election
- [ ] Stage 4: access control, and a restored collection
- [ ] Stage 5: an upgrade, and a shard key choice
- [ ] Final project: presented, and the fault resolved

## Next steps

- Take free courses at [MongoDB University](https://learn.mongodb.com/)
- Try the managed service, [MongoDB Atlas](https://www.mongodb.com/docs/atlas/)
