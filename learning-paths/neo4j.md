---
description: A step-by-step path from a first graph query to running Neo4j in production.
owner: Claude
status: draft
level: beginner
topics: [neo4j]
last_reviewed:
---

# Neo4j learning path

Neo4j stores data as a graph: nodes, and relationships between them. It suits questions about connections, such as fraud rings, recommendations, and dependencies. For lists, totals, and simple lookups, a relational database is usually better.

## Who this is for

Database engineers who are new to graph databases.

## Prerequisites

- Stage 1 of the [PostgreSQL DBA learning path](postgresql-dba.md), or equal experience with Linux
- Docker or a Linux VM
- A mentor who reviews your work at the end of each stage

## What you will be able to do

- Model data as a graph
- Query it with Cypher, and read query plans
- Import data from a relational database
- Secure, back up, and tune a server

## The stages

| Stage | Focus | Level |
|---|---|---|
| [1](#stage-1-first-steps) | First steps | Beginner |
| [2](#stage-2-modeling-and-import) | Modeling and import | Intermediate |
| [3](#stage-3-performance) | Performance | Intermediate |
| [4](#stage-4-security-and-backup) | Security and backup | Intermediate |
| [5](#stage-5-running-in-production) | Running in production | Advanced |

> **Practice only on your own computer or VMs**, with invented data, never on shared or production servers. The Community Edition runs on one server only. Online backup and clustering need the [Enterprise Edition](https://neo4j.com/docs/operations-manual/current/introduction/).

## Stage 1: First steps

| Topic | What to learn | Resource |
|---|---|---|
| Graphs | Nodes, relationships, labels, and properties | [What is a graph database?](https://neo4j.com/docs/getting-started/graph-database/) |
| Installation | Run Neo4j in Docker or on Linux | [Docker](https://neo4j.com/docs/operations-manual/current/docker/introduction/), [Installation](https://neo4j.com/docs/operations-manual/current/installation/) |
| Cypher | Find patterns with `MATCH` | [Cypher manual](https://neo4j.com/docs/cypher-manual/current/introduction/) |
| Courses | Free, with exercises | [GraphAcademy](https://graphacademy.neo4j.com/) |

**Practice:** create a small graph of people, teams, and projects. Find everyone who shares a project with you, then the people they work with.

**You are done when** you can write the second question in Cypher, and explain why it is harder in SQL.

## Stage 2: Modeling and import

| Topic | What to learn | Resource |
|---|---|---|
| Modeling | Decide what is a node, a relationship, or a property | [Graph data modeling](https://neo4j.com/docs/getting-started/data-modeling/) |
| Import | Load CSV files | [Import data](https://neo4j.com/docs/getting-started/data-import/) |
| Constraints | Keep data unique and complete | [Constraints](https://neo4j.com/docs/cypher-manual/current/schema/constraints/) |

**Practice:** import a few tables from a relational database. Turn the foreign keys into relationships.

**You are done when** you can run the import twice without creating duplicates.

## Stage 3: Performance

| Topic | What to learn | Resource |
|---|---|---|
| Indexes | They find the starting point of a query | [Indexes](https://neo4j.com/docs/cypher-manual/current/indexes/) |
| Plans | Read `EXPLAIN` and `PROFILE` | [Query plans and tuning](https://neo4j.com/docs/cypher-manual/current/planning-and-tuning/) |
| Memory | Heap and page cache | [Memory configuration](https://neo4j.com/docs/operations-manual/current/performance/memory-configuration/) |

**Practice:** find a query that reads far more than it returns. Improve it with an index, or by limiting the path length.

**You are done when** you can show the number of database hits before and after.

## Stage 4: Security and backup

| Topic | What to learn | Resource |
|---|---|---|
| Access | Users and roles. Check which parts need the Enterprise Edition. | [Authentication and authorization](https://neo4j.com/docs/operations-manual/current/authentication-authorization/) |
| Encryption | Use TLS for connections | [SSL framework](https://neo4j.com/docs/operations-manual/current/security/ssl-framework/) |
| Backup | An offline dump in Community, online backup in Enterprise | [Backup and restore](https://neo4j.com/docs/operations-manual/current/backup-restore/) |

**Practice:** turn on TLS. Dump the database, delete some nodes, and load the dump again.

**You are done when** the nodes are back, and you can say how long the database was offline.

## Stage 5: Running in production

You need an Enterprise license or trial for the cluster. Without one, read and discuss that part.

| Topic | What to learn | Resource |
|---|---|---|
| Monitoring | Metrics, logs, and slow queries | [Monitoring](https://neo4j.com/docs/operations-manual/current/monitoring/) |
| Clustering | Copies of a database on several servers | [Clustering](https://neo4j.com/docs/operations-manual/current/clustering/introduction/) |
| Upgrades | Versions are named by year and month | [Upgrade and migration guide](https://neo4j.com/docs/upgrade-migration-guide/current/) |

**Practice:** upgrade a test server to a newer version. If you can, build a three-server cluster and stop one server.

**You are done when** your data and queries work after the upgrade, and you can explain how a cluster survives a lost server.

## Final project

Build a small production-like system, and present it to the team:

- A graph imported from a relational database, with constraints
- Three useful questions answered quickly, and their plans
- TLS, backups, and a successful restore test
- One page on why this problem needs a graph database

Your mentor then causes a fault without warning. Find it, fix it, and write down what happened.

## Evidence of completion

Keep your work in a Git repository, **without passwords or keys**. Copy this checklist there, and let your mentor tick each item:

- [ ] Stage 1: a two-step question answered
- [ ] Stage 2: a repeatable import
- [ ] Stage 3: a query improved
- [ ] Stage 4: TLS, and a restore
- [ ] Stage 5: an upgrade
- [ ] Final project: presented, and the fault resolved

## Next steps

- Find communities and important nodes with [Graph Data Science](https://neo4j.com/docs/graph-data-science/current/)
