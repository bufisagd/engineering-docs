---
description: A step-by-step path from a standalone HBase server to operating a cluster on Hadoop.
owner: Claude
status: draft
level: beginner
topics: [hbase]
last_reviewed:
---

# HBase learning path

Apache HBase stores very large tables on top of Hadoop. It suits billions of rows that you read and write by key. It depends on HDFS and ZooKeeper, so a cluster has many parts to look after. Choose it mainly when you already run Hadoop.

## Who this is for

Database engineers who will look after HBase in a Hadoop environment.

## Prerequisites

- Stage 1 of the [PostgreSQL DBA learning path](postgresql-dba.md), or equal experience with Linux
- Basic knowledge of Java settings, such as heap size
- A computer with 16 GB of memory for the cluster stages
- A mentor who reviews your work at the end of each stage

## What you will be able to do

- Explain how HBase, HDFS, and ZooKeeper work together
- Design row keys that spread the load
- Find hot regions and slow compactions
- Back up, restore, and upgrade a cluster

## The stages

| Stage | Focus | Level |
|---|---|---|
| [1](#stage-1-first-steps) | First steps | Beginner |
| [2](#stage-2-the-parts-of-a-cluster) | The parts of a cluster | Intermediate |
| [3](#stage-3-schema-design) | Schema design | Intermediate |
| [4](#stage-4-security-and-backup) | Security and backup | Intermediate |
| [5](#stage-5-running-in-production) | Running in production | Advanced |

> **Practice only on your own computer or VMs**, with invented data, never on shared or production servers.

## Stage 1: First steps

| Topic | What to learn | Resource |
|---|---|---|
| Installation | Run HBase on one machine | [Getting started](https://hbase.apache.org/docs/getting-started) |
| Data model | Rows, column families, cells, and versions | [Data model](https://hbase.apache.org/docs/datamodel) |
| Shell | Create, read, scan, and delete | [HBase shell](https://hbase.apache.org/docs/shell) |

**Practice:** create a table of sensor readings. Use `put`, `get`, `scan`, and `delete`, and look at older versions of a cell.

**You are done when** you can explain how a column family differs from a column in SQL.

## Stage 2: The parts of a cluster

| Topic | What to learn | Resource |
|---|---|---|
| HDFS | How Hadoop stores and copies files | [HDFS architecture](https://hadoop.apache.org/docs/current/hadoop-project-dist/hadoop-hdfs/HdfsDesign.html) |
| ZooKeeper | How servers agree on who does what | [ZooKeeper](https://zookeeper.apache.org/doc/current/), [ZooKeeper in HBase](https://hbase.apache.org/docs/zookeeper) |
| HBase | The master, region servers, regions, the write-ahead log, and HFiles | [Architecture](https://hbase.apache.org/docs/architecture) |

**Practice:** run HBase in pseudo-distributed mode on HDFS. Write some rows, flush the table, and find its files in HDFS.

**You are done when** you can draw the path of a write from the client to HDFS.

## Stage 3: Schema design

The row key is the most important decision, because it is the only fast way to find a row.

| Topic | What to learn | Resource |
|---|---|---|
| Row keys | Avoid keys that only increase, such as a plain date | [Schema design](https://hbase.apache.org/docs/schema-design) |
| Regions | How many, and how large | [Region sizing](https://hbase.apache.org/docs/regionserver-sizing) |
| SQL | Add SQL and secondary indexes | [Apache Phoenix](https://phoenix.apache.org/) |

**Practice:** load data with a date as row key, then with a better key. Split the table in advance, and compare how the load spreads.

**You are done when** you can show both results, and explain which queries your key makes slow.

## Stage 4: Security and backup

| Topic | What to learn | Resource |
|---|---|---|
| Security | Kerberos login, and permissions for tables | [Security](https://hbase.apache.org/docs/security) |
| Backup | Snapshots, and full and incremental backups | [Backup and restore](https://hbase.apache.org/docs/backup-restore) |
| Operations | Tools for daily work | [Operational management](https://hbase.apache.org/docs/operational-management) |

**Practice:** take a snapshot, delete rows, and restore the table. Then copy the snapshot to another place.

**You are done when** the rows are back, and you can explain why a snapshot on the same HDFS is not enough.

## Stage 5: Running in production

| Topic | What to learn | Resource |
|---|---|---|
| Performance | Memory, block cache, compaction, and garbage collection | [Performance tuning](https://hbase.apache.org/docs/performance) |
| Faults | Read the logs, and repair regions | [Troubleshooting](https://hbase.apache.org/docs/troubleshooting) |
| Upgrades | Which versions fit together, and how to upgrade without stopping | [Upgrading](https://hbase.apache.org/docs/upgrading) |

**Practice:** on a cluster with at least two region servers, stop one while a script is writing. Then write an upgrade plan that includes Hadoop and ZooKeeper.

**You are done when** you can say how long some rows were unavailable, and your mentor accepts the plan.

## Final project

Build a small production-like system, and present it to the team:

- A small cluster with HDFS, ZooKeeper, and at least two region servers
- A row key design, with the queries it supports
- A backup kept outside the cluster, and a successful restore test
- Monitoring of regions, compactions, and garbage collection

Your mentor then causes a fault without warning. Find it, fix it, and write down what happened.

## Evidence of completion

Keep your work in a Git repository, **without passwords or keys**. Copy this checklist there, and let your mentor tick each item:

- [ ] Stage 1: the data model explained
- [ ] Stage 2: a write traced to HDFS
- [ ] Stage 3: two row keys compared
- [ ] Stage 4: a restored table
- [ ] Stage 5: a lost region server, and an upgrade plan
- [ ] Final project: presented, and the fault resolved

## Next steps

- Compare with [Cassandra](cassandra.md), which has no separate storage layer
- Compare with Bigtable, the service that inspired HBase, in the [Google Cloud path](gcp-database-engineer.md)
