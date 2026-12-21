---
description: A step-by-step path from a local CockroachDB cluster to running a distributed SQL database in production.
owner: Claude
status: draft
level: beginner
topics: [cockroachdb]
last_reviewed:
---

# CockroachDB learning path

CockroachDB is a distributed SQL database. It spreads data over several servers, and keeps working when one fails. Applications connect with the PostgreSQL protocol, but it is a different database inside. Choose it when one server is not enough or an outage is very costly. A single PostgreSQL server is simpler.

## Who this is for

Database engineers who know SQL and are new to distributed databases.

## Prerequisites

- Stages 1 to 3 of the [PostgreSQL DBA learning path](postgresql-dba.md), or equal experience
- A computer that can run three small nodes
- A mentor who reviews your work at the end of each stage

## What you will be able to do

- Explain ranges, replicas, and quorum
- Design keys that spread the load
- Handle transaction retries
- Secure, back up, and upgrade a cluster

## The stages

| Stage | Focus | Level |
|---|---|---|
| [1](#stage-1-first-steps) | First steps | Beginner |
| [2](#stage-2-how-it-works) | How it works | Intermediate |
| [3](#stage-3-schema-design-and-performance) | Schema design and performance | Intermediate |
| [4](#stage-4-security-and-backup) | Security and backup | Intermediate |
| [5](#stage-5-running-in-production) | Running in production | Advanced |

> **Practice only on your own computer or VMs**, with invented data, never on shared or production servers. Self-hosted clusters may need a license key, so read the [licensing FAQ](https://docs.cockroachlabs.com/docs/stable/licensing-faqs) first.

## Stage 1: First steps

| Topic | What to learn | Resource |
|---|---|---|
| Local cluster | Start three nodes on your computer | [Start a local cluster](https://docs.cockroachlabs.com/docs/stable/start-a-local-cluster) |
| SQL shell | Connect and run queries | [cockroach sql](https://docs.cockroachlabs.com/docs/stable/cockroach-sql) |
| DB Console | See nodes, queries, and storage | [DB Console](https://docs.cockroachlabs.com/docs/stable/ui-overview) |
| Compatibility | Which PostgreSQL features are missing or different | [PostgreSQL compatibility](https://docs.cockroachlabs.com/docs/stable/postgresql-compatibility) |

**Practice:** start three nodes, and load a sample workload with [`cockroach workload`](https://docs.cockroachlabs.com/docs/stable/cockroach-workload). Stop one node while it runs.

**You are done when** queries continue with one node down, and you can list three PostgreSQL features that work differently.

## Stage 2: How it works

| Topic | What to learn | Resource |
|---|---|---|
| Layers | The path of a query from SQL to disk | [Architecture overview](https://docs.cockroachlabs.com/docs/stable/architecture/overview) |
| Replication | Data is split into ranges, and each range has several replicas. Most of them must agree on a write. | [Replication layer](https://docs.cockroachlabs.com/docs/stable/architecture/replication-layer) |
| Transactions | Serializable isolation by default, and what happens when two transactions conflict | [Transaction layer](https://docs.cockroachlabs.com/docs/stable/architecture/transaction-layer) |

**Practice:** in a three-node cluster, stop one node, then a second one. Watch the DB Console each time.

**You are done when** you can explain why the cluster survives the first loss but not the second.

## Stage 3: Schema design and performance

| Topic | What to learn | Resource |
|---|---|---|
| Keys | Avoid keys that only increase, because all new rows then go to one place | [Performance best practices](https://docs.cockroachlabs.com/docs/stable/performance-best-practices-overview), [Hash-sharded indexes](https://docs.cockroachlabs.com/docs/stable/hash-sharded-indexes) |
| Plans | Find full scans and network trips | [EXPLAIN ANALYZE](https://docs.cockroachlabs.com/docs/stable/explain-analyze) |
| Retries | The application must repeat a transaction after error `40001` | [Transaction retry errors](https://docs.cockroachlabs.com/docs/stable/transaction-retry-error-reference) |
| Schema changes | Change tables while the application runs | [Online schema changes](https://docs.cockroachlabs.com/docs/stable/online-schema-changes) |

**Practice:** compare inserts into a table with a sequential key and one with a random UUID key. Then write a small script that retries failed transactions.

**You are done when** you can show the difference in the DB Console, and your script survives a conflict.

## Stage 4: Security and backup

| Topic | What to learn | Resource |
|---|---|---|
| Secure cluster | Certificates for nodes and users | [Secure local cluster](https://docs.cockroachlabs.com/docs/stable/secure-a-cluster) |
| Access | Users, roles, and privileges | [Authorization](https://docs.cockroachlabs.com/docs/stable/security-reference/authorization) |
| Backup | Full and incremental backups, schedules, and restore to a point in time | [Backup and restore](https://docs.cockroachlabs.com/docs/stable/backup-and-restore-overview) |

**Practice:** build a secure cluster with a read-only user. Take a backup, drop a table, and restore it.

**You are done when** insecure connections are refused, and the table is back.

## Stage 5: Running in production

| Topic | What to learn | Resource |
|---|---|---|
| Checklist | Hardware, topology, load balancing, clocks | [Production checklist](https://docs.cockroachlabs.com/docs/stable/recommended-production-settings) |
| Several regions | What it costs in write speed to survive the loss of a region | [Multi-region overview](https://docs.cockroachlabs.com/docs/stable/multiregion-overview) |
| Upgrades | One node at a time, without stopping the cluster | [Upgrade a cluster](https://docs.cockroachlabs.com/docs/stable/upgrade-cockroach-version) |
| Migration | Move an existing database | [Migration overview](https://docs.cockroachlabs.com/docs/molt/migration-overview) |

**Practice:** upgrade a three-node cluster while a workload runs. Then add a fourth node, and remove one of the old ones.

**You are done when** the workload never stopped, and you can explain how data moved between the nodes.

## Final project

Build a small production-like system, and present it to the team:

- A secure three-node cluster behind a load balancer
- Scheduled backups, and a successful restore test
- A schema without hot spots, and an application that retries
- One page on why this workload needs CockroachDB instead of PostgreSQL

Your mentor then causes a fault without warning. Find it, fix it, and write down what happened.

## Evidence of completion

Keep your work in a Git repository, **without passwords or keys**. Copy this checklist there, and let your mentor tick each item:

- [ ] Stage 1: a cluster that survives one lost node
- [ ] Stage 2: quorum explained
- [ ] Stage 3: two key designs compared, and a retry script
- [ ] Stage 4: a secure cluster, and a restored table
- [ ] Stage 5: an upgrade without downtime
- [ ] Final project: presented, and the fault resolved

## Next steps

- Compare with other distributed SQL databases, such as Spanner ([Google Cloud](gcp-database-engineer.md)) and Aurora DSQL ([AWS](aws-database-engineer.md))
