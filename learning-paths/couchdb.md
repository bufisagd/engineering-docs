---
description: A step-by-step path from a first CouchDB document to replication, conflict handling, and clusters.
owner: Claude
status: draft
level: beginner
topics: [couchdb]
last_reviewed:
---

# CouchDB learning path

Apache CouchDB stores JSON documents, and you use it over HTTP. Its strength is replication: copies can work offline and join again later. It suits mobile and field applications. It is a poor choice for changing queries and for transactions over many documents.

## Who this is for

Database engineers who will support applications that work offline or in several places.

## Prerequisites

- Stage 1 of the [PostgreSQL DBA learning path](postgresql-dba.md), or equal experience with Linux
- Basic knowledge of HTTP and JSON
- Docker or a Linux VM
- A mentor who reviews your work at the end of each stage

## What you will be able to do

- Work with documents and revisions over HTTP
- Query with Mango and with views
- Replicate databases, and resolve conflicts
- Secure, back up, and run a cluster

## The stages

| Stage | Focus | Level |
|---|---|---|
| [1](#stage-1-first-steps) | First steps | Beginner |
| [2](#stage-2-queries) | Queries | Intermediate |
| [3](#stage-3-replication-and-conflicts) | Replication and conflicts | Intermediate |
| [4](#stage-4-security-and-maintenance) | Security and maintenance | Intermediate |
| [5](#stage-5-clusters-and-upgrades) | Clusters and upgrades | Advanced |

> **Practice only on your own computer or VMs**, with invented data, never on shared or production servers.

## Stage 1: First steps

| Topic | What to learn | Resource |
|---|---|---|
| Overview | What CouchDB is, and how it differs from SQL databases | [Technical overview](https://docs.couchdb.org/en/stable/intro/overview.html) |
| Installation | Install it on Linux or with Docker | [Installation](https://docs.couchdb.org/en/stable/install/index.html) |
| Tour | Use the API with `curl`, and the web interface Fauxton | [Getting started](https://docs.couchdb.org/en/stable/intro/tour.html) |

**Practice:** create a database, and add, change, and delete documents with `curl`. Then update a document with an old `_rev`.

**You are done when** you can explain why CouchDB refused the last update.

## Stage 2: Queries

| Topic | What to learn | Resource |
|---|---|---|
| Mango | Simple queries in JSON, with indexes | [_find](https://docs.couchdb.org/en/stable/api/database/find.html) |
| Views | Indexes built with map and reduce functions | [Introduction to views](https://docs.couchdb.org/en/stable/ddocs/views/intro.html) |
| Partitions | Faster queries when data has a natural group | [Partitioned databases](https://docs.couchdb.org/en/stable/partitioned-dbs/index.html) |

**Practice:** answer the same question with a Mango query and with a view. Add a lot of documents, and measure both.

**You are done when** you can explain why the first read of a new view is slow.

## Stage 3: Replication and conflicts

This is the main reason to use CouchDB, so take your time.

| Topic | What to learn | Resource |
|---|---|---|
| Consistency | Why copies can differ for a while | [Eventual consistency](https://docs.couchdb.org/en/stable/intro/consistency.html) |
| Replication | Once or continuous, in one or both directions | [Introduction to replication](https://docs.couchdb.org/en/stable/replication/intro.html) |
| Conflicts | CouchDB picks a winner, but keeps the other version. Your application must resolve it. | [Conflict model](https://docs.couchdb.org/en/stable/replication/conflicts.html) |
| In the browser | A database that syncs with CouchDB | [PouchDB](https://pouchdb.com/) |

**Practice:** replicate two databases in both directions. Stop the replication, change the same document on both sides, and start it again.

**You are done when** you can find the conflict, show both versions, and resolve it without losing data.

## Stage 4: Security and maintenance

| Topic | What to learn | Resource |
|---|---|---|
| Security | Admins, members, and who can read a database | [Security](https://docs.couchdb.org/en/stable/intro/security.html) |
| Compaction | Remove old revisions to free disk space | [Compaction](https://docs.couchdb.org/en/stable/maintenance/compaction.html) |
| Backup | Copy files, or replicate to another server | [Backups](https://docs.couchdb.org/en/stable/maintenance/backups.html) |

**Practice:** limit a database to one user. Update a document thousands of times, and compact the database. Then restore it from a backup.

**You are done when** other users are refused, and you can show the file size before and after compaction.

## Stage 5: Clusters and upgrades

| Topic | What to learn | Resource |
|---|---|---|
| Theory | Shards, replicas, and quorum | [Cluster theory](https://docs.couchdb.org/en/stable/cluster/theory.html) |
| Setup | Join three nodes | [Cluster setup](https://docs.couchdb.org/en/stable/setup/cluster.html) |
| Shards | Move shards between nodes | [Shard management](https://docs.couchdb.org/en/stable/cluster/sharding.html) |
| Performance and upgrades | What to tune, and what to check before a new version | [Performance](https://docs.couchdb.org/en/stable/maintenance/performance.html), [Upgrading](https://docs.couchdb.org/en/stable/install/upgrading.html) |

**Practice:** build a three-node cluster, and stop one node while a script is writing.

**You are done when** reads and writes continue, and you can explain which nodes answered.

## Final project

Build a small production-like system, and present it to the team:

- A three-node cluster with TLS and limited users
- A second site, or a browser app, that works offline and syncs later
- A tested way to find and resolve conflicts
- A backup, and a successful restore test

Your mentor then causes a fault without warning. Find it, fix it, and write down what happened.

## Evidence of completion

Keep your work in a Git repository, **without passwords or keys**. Copy this checklist there, and let your mentor tick each item:

- [ ] Stage 1: a refused update explained
- [ ] Stage 2: a Mango query and a view compared
- [ ] Stage 3: a conflict resolved
- [ ] Stage 4: a private database, and a restore
- [ ] Stage 5: a cluster that survives one lost node
- [ ] Final project: presented, and the fault resolved

## Next steps

- Build a small offline app with [PouchDB](https://pouchdb.com/)
- Compare with [MongoDB](mongodb.md), which also stores documents
