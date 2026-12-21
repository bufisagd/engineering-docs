---
description: A step-by-step path from a first search to running a secure Elasticsearch 9 cluster.
owner: Claude
status: draft
level: beginner
topics: [elasticsearch]
last_reviewed:
---

# Elasticsearch learning path

Elasticsearch is a search engine for text, logs, and metrics. It finds and ranks results quickly, even in large amounts of data. Use it next to your main database, not instead of it, so that you can always build the search data again. This path uses version 9.

## Who this is for

Database engineers who will look after Elasticsearch clusters.

## Prerequisites

- Stage 1 of the [PostgreSQL DBA learning path](postgresql-dba.md), or equal experience with Linux
- Basic knowledge of HTTP and JSON
- Docker, with 8 GB of free memory
- A mentor who reviews your work at the end of each stage

## What you will be able to do

- Design mappings, and write searches
- Size shards, and manage old data
- Secure a cluster, and restore a snapshot
- Find out why a cluster is yellow or red

## The stages

| Stage | Focus | Level |
|---|---|---|
| [1](#stage-1-first-steps) | First steps | Beginner |
| [2](#stage-2-mappings-and-analysis) | Mappings and analysis | Intermediate |
| [3](#stage-3-clusters-and-shards) | Clusters and shards | Intermediate |
| [4](#stage-4-security-and-data-lifecycle) | Security and data lifecycle | Intermediate |
| [5](#stage-5-running-in-production) | Running in production | Advanced |

> **Practice only on your own computer or VMs**, with invented data, never on shared or production servers. Some features need a paid plan. Check the [subscriptions page](https://www.elastic.co/subscriptions) before you design with one.

## Stage 1: First steps

| Topic | What to learn | Resource |
|---|---|---|
| Installation | Run Elasticsearch and Kibana on your computer | [Local quickstart](https://www.elastic.co/docs/deploy-manage/deploy/self-managed/local-development-installation-quickstart) |
| Data | Documents, indices, and data streams | [The data store](https://www.elastic.co/docs/manage-data/data-store) |
| Search | Ask questions in JSON, or in the pipe language ES\|QL | [Query DSL](https://www.elastic.co/docs/explore-analyze/query-filter/languages/querydsl), [ES\|QL](https://www.elastic.co/docs/reference/query-languages/esql) |

**Practice:** load a set of products, and search them by text, price, and category.

**You are done when** you can explain why the results come in that order.

## Stage 2: Mappings and analysis

| Topic | What to learn | Resource |
|---|---|---|
| Mappings | Field types, and the difference between `text` and `keyword` | [Mapping](https://www.elastic.co/docs/manage-data/data-store/mapping) |
| Analysis | How text becomes searchable words | [Text analysis](https://www.elastic.co/docs/manage-data/data-store/text-analysis) |
| Aggregations | Counts, totals, and groups | [Aggregations](https://www.elastic.co/docs/explore-analyze/query-filter/aggregations) |

**Practice:** define the mapping yourself instead of letting Elasticsearch guess. Then change the type of a field, which means building a new index.

**You are done when** you can switch the application to the new index with an alias, without an interruption.

## Stage 3: Clusters and shards

| Topic | What to learn | Resource |
|---|---|---|
| Cluster | Nodes, primary shards, and replicas | [Clusters, nodes, and shards](https://www.elastic.co/docs/deploy-manage/distributed-architecture/clusters-nodes-shards) |
| Shard size | Too many small shards slow the cluster down | [Size your shards](https://www.elastic.co/docs/deploy-manage/production-guidance/optimize-performance/size-shards) |
| Health | What green, yellow, and red mean | [Red or yellow status](https://www.elastic.co/docs/troubleshoot/elasticsearch/red-yellow-cluster-status) |

**Practice:** build a three-node cluster. Stop one node, and watch the health change and recover.

**You are done when** you can explain why a single node with replicas is always yellow, and why red means missing data.

## Stage 4: Security and data lifecycle

| Topic | What to learn | Resource |
|---|---|---|
| Security | Keep login and TLS turned on | [Security](https://www.elastic.co/docs/deploy-manage/security) |
| Access | Users, roles, and API keys | [Users and roles](https://www.elastic.co/docs/deploy-manage/users-roles) |
| Old data | Roll over and delete indices automatically | [Index lifecycle management](https://www.elastic.co/docs/manage-data/lifecycle/index-lifecycle-management), [Data streams](https://www.elastic.co/docs/manage-data/data-store/data-streams) |
| Backup | Snapshots are the only safe backup. Do not copy the data files. | [Snapshot and restore](https://www.elastic.co/docs/deploy-manage/tools/snapshot-and-restore) |

**Practice:** send logs to a data stream that deletes old data. Create a read-only API key. Delete an index, and restore it from a snapshot.

**You are done when** old data disappears by itself, the key cannot write, and the index is back.

## Stage 5: Running in production

| Topic | What to learn | Resource |
|---|---|---|
| Production setup | Memory, node roles, and resilience | [Production guidance](https://www.elastic.co/docs/deploy-manage/production-guidance) |
| Speed | Make searches faster | [Tune for search speed](https://www.elastic.co/docs/deploy-manage/production-guidance/optimize-performance/search-speed) |
| Monitoring | Heap, disk space, and slow searches | [Monitoring](https://www.elastic.co/docs/deploy-manage/monitor) |
| Upgrades | Order of steps, and checks before you start | [Upgrade](https://www.elastic.co/docs/deploy-manage/upgrade) |
| Faults | Common problems and fixes | [Troubleshooting](https://www.elastic.co/docs/troubleshoot/elasticsearch) |

**Practice:** upgrade a three-node cluster one node at a time, while a script searches and writes.

**You are done when** the script never failed for long, and the cluster is green again.

## Final project

Build a small production-like system, and present it to the team:

- A three-node cluster with TLS and limited roles
- A search index filled from a main database, and a tested way to rebuild it
- Automatic removal of old data, and a successful snapshot restore
- Alerts for disk space, heap, and cluster health

Your mentor then causes a fault without warning. Find it, fix it, and write down what happened.

## Evidence of completion

Keep your work in a Git repository, **without passwords or keys**. Copy this checklist there, and let your mentor tick each item:

- [ ] Stage 1: a ranked search explained
- [ ] Stage 2: a mapping change without an interruption
- [ ] Stage 3: a lost node, and recovery
- [ ] Stage 4: a data lifecycle, and a restored index
- [ ] Stage 5: a rolling upgrade
- [ ] Final project: presented, and the fault resolved

## Next steps

- Compare with [PostgreSQL full text search](https://www.postgresql.org/docs/18/textsearch.html), which is often enough for small projects
