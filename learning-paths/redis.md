---
description: A step-by-step path from a first Redis key to a secure, highly available Redis cluster.
owner: Claude
status: draft
level: beginner
topics: [redis]
last_reviewed:
---

# Redis learning path

Redis keeps data in memory, which makes it very fast. Teams use it for caches, sessions, counters, queues, and rate limits. Before you build anything, ask one question: what happens if this data is lost? If the answer is bad, keep the main copy in another database.

## Who this is for

Database engineers who will look after Redis servers.

## Prerequisites

- Stage 1 of the [PostgreSQL DBA learning path](postgresql-dba.md), or equal experience with Linux
- Docker or a Linux VM
- A mentor who reviews your work at the end of each stage

## What you will be able to do

- Choose a data type for a problem
- Keep memory under control
- Explain what can be lost, and how to reduce it
- Secure Redis, and make it highly available

## The stages

| Stage | Focus | Level |
|---|---|---|
| [1](#stage-1-first-steps) | First steps | Beginner |
| [2](#stage-2-memory-and-speed) | Memory and speed | Intermediate |
| [3](#stage-3-persistence-and-security) | Persistence and security | Intermediate |
| [4](#stage-4-high-availability) | High availability | Intermediate |
| [5](#stage-5-running-in-production) | Running in production | Advanced |

> **Practice only on your own computer or VMs**, with invented data, never on shared or production servers. [Valkey](https://valkey.io/) is an open source project that started from Redis. Most of this path applies to it too. Check the [Redis licenses](https://redis.io/legal/licenses/) before you choose.

## Stage 1: First steps

| Topic | What to learn | Resource |
|---|---|---|
| Installation | Install Redis, and use `redis-cli` | [Install Redis](https://redis.io/docs/latest/operate/oss_and_stack/install/) |
| Data types | Strings, hashes, lists, sets, sorted sets, streams | [Data types](https://redis.io/docs/latest/develop/data-types/) |
| Keys | Good names, and expiry times | [Keys and values](https://redis.io/docs/latest/develop/using-commands/keyspace/) |

**Practice:** build a session store, a counter, and a leaderboard. Give the sessions an expiry time.

**You are done when** you can explain why you chose each data type.

## Stage 2: Memory and speed

| Topic | What to learn | Resource |
|---|---|---|
| Eviction | What Redis does when memory is full | [Key eviction](https://redis.io/docs/latest/develop/reference/eviction/) |
| Memory use | Find large keys, and save space | [Memory optimization](https://redis.io/docs/latest/operate/oss_and_stack/management/optimization/memory-optimization/) |
| Latency | One slow command makes everyone wait. Use `SCAN`, not `KEYS`. | [Diagnose latency](https://redis.io/docs/latest/operate/oss_and_stack/management/optimization/latency/), [SLOWLOG](https://redis.io/docs/latest/commands/slowlog/) |
| Load tests | Measure your own server | [redis-benchmark](https://redis.io/docs/latest/operate/oss_and_stack/management/optimization/benchmarks/) |

**Practice:** set a small `maxmemory`, and fill Redis until it is full. Try `noeviction` and `allkeys-lru`.

**You are done when** you can explain both results, and choose a policy for a cache and for a queue.

## Stage 3: Persistence and security

| Topic | What to learn | Resource |
|---|---|---|
| Persistence | Snapshots (RDB) and the append-only file (AOF) | [Persistence](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/) |
| Security | Never put Redis on the public internet | [Security](https://redis.io/docs/latest/operate/oss_and_stack/management/security/) |
| Users | Limit commands and keys for each application | [Access control lists](https://redis.io/docs/latest/operate/oss_and_stack/management/security/acl/) |
| Encryption | Use TLS | [TLS](https://redis.io/docs/latest/operate/oss_and_stack/management/security/encryption/) |

**Practice:** write data in a loop, kill the server with `kill -9`, and start it again. Repeat with RDB only, and with AOF. Then create a user that can only read keys starting with `app:`.

**You are done when** you can say how much data each setting lost, and the limited user cannot read other keys.

## Stage 4: High availability

Replication is asynchronous, so a failover can lose the newest writes.

| Topic | What to learn | Resource |
|---|---|---|
| Replication | Keep a copy on another server | [Replication](https://redis.io/docs/latest/operate/oss_and_stack/management/replication/) |
| Sentinel | Automatic failover for one data set | [Sentinel](https://redis.io/docs/latest/operate/oss_and_stack/management/sentinel/) |
| Cluster | Spread data over several servers | [Redis Cluster](https://redis.io/docs/latest/operate/oss_and_stack/management/scaling/), [Cluster specification](https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/) |

**Practice:** build one primary and two replicas with three Sentinels. Stop the primary while a script is writing.

**You are done when** you can say how long the failover took, which writes were lost, and when you would choose Cluster instead.

## Stage 5: Running in production

| Topic | What to learn | Resource |
|---|---|---|
| Administration | Linux settings, and upgrades without downtime | [Administration](https://redis.io/docs/latest/operate/oss_and_stack/management/admin/) |
| Monitoring | Memory, hit rate, connections, and replication | [INFO](https://redis.io/docs/latest/commands/info/) |
| Backup | Copy RDB files to another place | [Persistence](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/) |

**Practice:** restore a server from a copied RDB file. Then upgrade a replica, and make it the primary.

**You are done when** the data is complete, and the application was interrupted only during the switch.

## Final project

Build a small production-like system, and present it to the team:

- One primary, two replicas, and three Sentinels, with TLS and limited users
- A memory limit and an eviction policy, with the reason for each
- A backup, and a successful restore test
- A test that shows the application still works when Redis is down

Your mentor then causes a fault without warning. Find it, fix it, and write down what happened.

## Evidence of completion

Keep your work in a Git repository, **without passwords or keys**. Copy this checklist there, and let your mentor tick each item:

- [ ] Stage 1: three data types chosen
- [ ] Stage 2: two eviction policies compared
- [ ] Stage 3: data loss measured, and a limited user
- [ ] Stage 4: a timed failover
- [ ] Stage 5: a restore, and an upgrade
- [ ] Final project: presented, and the fault resolved

## Next steps

- Learn caching patterns: what to cache, for how long, and how to refresh it
- Try a managed service: [AWS](aws-database-engineer.md), [Google Cloud](gcp-database-engineer.md), or [Alibaba Cloud](alibaba-cloud-database-engineer.md)
