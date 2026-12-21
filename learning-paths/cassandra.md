---
description: A step-by-step path from a first Cassandra 5.0 table to operating a multi-node cluster.
owner: Claude
status: draft
level: beginner
topics: [cassandra]
last_reviewed:
---

# Cassandra learning path

Apache Cassandra spreads data over many equal servers, and no server is the leader. It suits very high write volumes and systems that must always accept writes. It needs a careful design, at least three servers, and regular maintenance. For smaller systems, PostgreSQL is simpler. This path uses version 5.0.

## Who this is for

Database engineers who know SQL and will look after Cassandra clusters.

## Prerequisites

- Stage 1 of the [PostgreSQL DBA learning path](postgresql-dba.md), or equal experience with Linux
- A computer that can run three nodes (16 GB of memory is comfortable)
- A mentor who reviews your work at the end of each stage

## What you will be able to do

- Design tables from queries
- Choose a replication factor and consistency level
- Explain tombstones, compaction, and repair
- Add, replace, and upgrade nodes without downtime

## The stages

| Stage | Focus | Level |
|---|---|---|
| [1](#stage-1-first-steps) | First steps | Beginner |
| [2](#stage-2-data-modeling) | Data modeling | Intermediate |
| [3](#stage-3-how-cassandra-works) | How Cassandra works | Intermediate |
| [4](#stage-4-operations) | Operations | Intermediate |
| [5](#stage-5-running-in-production) | Running in production | Advanced |

> **Practice only on your own computer or VMs**, with invented data, never on shared or production servers.

## Stage 1: First steps

| Topic | What to learn | Resource |
|---|---|---|
| Quickstart | Start Cassandra in Docker | [Quickstart](https://cassandra.apache.org/_/quickstart.html) |
| Installation | Install and configure it on Linux | [Installing](https://cassandra.apache.org/doc/latest/cassandra/installing/installing.html), [Getting started](https://cassandra.apache.org/doc/latest/cassandra/getting-started/index.html) |
| CQL | It looks like SQL, but has no joins | [CQL](https://cassandra.apache.org/doc/latest/cassandra/developing/cql/index.html) |

**Practice:** create a keyspace and a table of sensor readings. Then filter on a column that is not part of the key.

**You are done when** you can explain why Cassandra refuses the query, and why `ALLOW FILTERING` is not the answer.

## Stage 2: Data modeling

Write one table for each query. Storing the same data twice is normal here.

| Topic | What to learn | Resource |
|---|---|---|
| Modeling | Partition keys and clustering columns | [Data modeling](https://cassandra.apache.org/doc/latest/cassandra/developing/data-modeling/intro.html) |
| Indexes | When an index helps, and when you need another table | [Storage-attached indexing](https://cassandra.apache.org/doc/latest/cassandra/developing/cql/indexing/sai/sai-overview.html) |

**Practice:** design tables for four questions about the sensor readings. Make sure that no partition grows forever.

**You are done when** each question reads one partition, and you can estimate the size of the largest one.

## Stage 3: How Cassandra works

| Topic | What to learn | Resource |
|---|---|---|
| Distribution | The ring, replicas, and consistency levels | [Dynamo](https://cassandra.apache.org/doc/latest/cassandra/architecture/dynamo.html) |
| Storage | Commit log, memtables, and SSTables | [Storage engine](https://cassandra.apache.org/doc/latest/cassandra/architecture/storage-engine.html) |
| Deletes | A delete writes a marker, called a tombstone | [Tombstones](https://cassandra.apache.org/doc/latest/cassandra/managing/operating/compaction/tombstones.html) |
| Compaction | Merges files, and removes old data | [Compaction](https://cassandra.apache.org/doc/latest/cassandra/managing/operating/compaction/index.html) |

**Practice:** build a three-node cluster with replication factor 3. Stop one node, then two, and try reads and writes with `ONE`, `QUORUM`, and `ALL`.

**You are done when** you can fill in a table of what works in each case, and explain it.

## Stage 4: Operations

Two jobs need a plan from the first day: regular repair, and off-site backups.

| Topic | What to learn | Resource |
|---|---|---|
| nodetool | The main tool for daily work | [nodetool](https://cassandra.apache.org/doc/latest/cassandra/managing/tools/nodetool/nodetool.html) |
| Repair | Run it more often than `gc_grace_seconds`, or deleted data can return | [Repair](https://cassandra.apache.org/doc/latest/cassandra/managing/operating/repair.html) |
| Backup | Snapshots on each node, copied to another place | [Backups](https://cassandra.apache.org/doc/latest/cassandra/managing/operating/backups.html) |
| Security | Turn on login, permissions, and TLS. Login is off by default. | [Security](https://cassandra.apache.org/doc/latest/cassandra/managing/operating/security.html) |

**Practice:** turn on login, and create a limited role. Take a snapshot, truncate a table, and restore it. Then run a repair.

**You are done when** the data is back, and you have a written schedule for repairs and backups.

## Stage 5: Running in production

| Topic | What to learn | Resource |
|---|---|---|
| Nodes | Add, replace, and remove nodes | [Topology changes](https://cassandra.apache.org/doc/latest/cassandra/managing/operating/topo_changes.html) |
| Monitoring | Latency, pending compactions, and dropped messages | [Metrics](https://cassandra.apache.org/doc/latest/cassandra/managing/operating/metrics.html) |
| Faults | Find the slow or broken node | [Troubleshooting](https://cassandra.apache.org/doc/latest/cassandra/troubleshooting/index.html) |
| Upgrades | One node at a time. Read the notes for every version in between. | [NEWS.txt](https://github.com/apache/cassandra/blob/trunk/NEWS.txt) |

**Practice:** while a script is writing, add a fourth node. Then destroy one node, and replace it.

**You are done when** the script never stopped, and `nodetool status` shows a healthy cluster.

## Final project

Build a small production-like system, and present it to the team:

- A cluster of at least three nodes, with login and TLS
- Tables designed from a list of queries
- Scheduled repairs and backups, and a successful restore test
- Monitoring of latency, disk space, and pending compactions

Your mentor then causes a fault without warning. Find it, fix it, and write down what happened.

## Evidence of completion

Keep your work in a Git repository, **without passwords or keys**. Copy this checklist there, and let your mentor tick each item:

- [ ] Stage 1: a refused query explained
- [ ] Stage 2: four tables for four questions
- [ ] Stage 3: a table of consistency levels
- [ ] Stage 4: a restore, and a repair schedule
- [ ] Stage 5: a node added, and a node replaced
- [ ] Final project: presented, and the fault resolved

## Next steps

- Compare with [HBase](hbase.md) and [DynamoDB](dynamodb.md)
