# Knowledge Base

The knowledge base helps engineers learn, understand, and look up technical information.

## The four documentation types

| Type | Reader's need | Example: Bash |
|---|---|---|
| Tutorial | "Help me learn by doing." | Write your first Bash script |
| How-to | "I need to complete this task." | Find and inspect a process |
| Explanation | "Help me understand why/how." | How a shell expands variables and commands |
| Reference | "I need to look up exact information." | Bash parameter expansion quick reference |

### Tutorials

A tutorial is a guided learning experience. It should help a beginner complete a small, meaningful outcome. Explain prerequisites, provide steps in order, and show what success looks like.

### How-to guides

A how-to guide helps a reader accomplish a specific task. Assume the reader has some basic knowledge. Focus on the steps, decisions, and validation needed to complete the task.

### Explanations

An explanation builds understanding. Describe the context, mechanisms, design choices, trade-offs, and implications. It is not primarily a sequence of instructions.

### References

A reference is an accurate lookup resource. Prioritize completeness, precision, stable terminology, syntax, parameters, constraints, and examples. Avoid turning it into a long tutorial.

## Writing guidance: explain clearly

For learning-oriented and explanatory content, use these prompts:

- What is the thing?
- What problem does it solve?
- How does it work?
- What is a concrete example?
- What are its limits or common misunderstandings?

It is a writing aid, not a rigid template. A short reference page does not need to answer every question.

## Document metadata

Start every document, except `README.md` files, with this block:

```yaml
---
description: One sentence on what the document covers, including the product version.
owner: Name
status: draft
level: beginner
topics: [postgresql, architecture]
last_reviewed: 2026-01-31
---
```

| Field | Meaning |
|---|---|
| `description` | What the document covers, in one sentence. Name the product version if it matters. |
| `owner` | Who keeps the document correct. One name, not a team. |
| `status` | `draft`: not fully validated. `validated`: someone has confirmed it works. `deprecated`: do not use. |
| `level` | `beginner`: no knowledge of the topic needed. `intermediate`: knows the basics and uses the system. `advanced`: can operate it in production. |
| `topics` | Tags from the list below. |
| `last_reviewed` | Date (`YYYY-MM-DD`) when someone last confirmed that the content is correct. Leave it empty until then. Fixing a typo is not a review. |

Conventions:

- Name files after the topic, without a version: `postgresql-tune-autovacuum.md`. Leave the version out of the title too, and state it in the description and the text.
- In a page with commands to run, add a visible note while it is a draft. Say what was tested, and on which version.
- In references, mark what is new or changed in a version with a tag such as **[18]**, and explain the tag at the top. Elsewhere, write "new in version 18".

Write each document for **one level**. If part of it needs much more knowledge than the rest, move that part to its own document and link to it.

Allowed topics: `ai`, `alibaba-cloud`, `analytics`, `architecture`, `automation`, `aws`, `cassandra`, `cloudnativepg`, `cockroachdb`, `configuration`, `couchdb`, `data-modeling`, `dynamodb`, `elasticsearch`, `gcp`, `geospatial`, `hbase`, `high-availability`, `installation`, `locking`, `migration`, `mongodb`, `monitoring`, `mysql`, `neo4j`, `neon`, `oracle`, `performance`, `postgresql`, `redis`, `replication`, `rhel`, `security`, `sql-server`, `storage`, `supabase`, `time-series`, `troubleshooting`, `vacuum`, `wal`. Reuse a tag where possible. If you need a new one, add it to this list in the same commit.

## Related content

Operationally approved procedures belong in [`../runbook/`](../runbook/README.md). Project-specific plans and outcomes belong in [`../projects/`](../projects/README.md). Link between them when useful; avoid maintaining two competing copies of the same instructions.

## Table of Contents

New to a topic? Start with the beginner documents, then move on to intermediate and advanced.

### Tutorials

| Level | Document | About |
|---|---|---|
| Beginner | [Set up PostgreSQL on RHEL](tutorials/postgresql-setup-on-rhel.md) | Install PostgreSQL 18 on RHEL, create a first database, and load data into it. |
| Intermediate | [Explore a running PostgreSQL server](tutorials/postgresql-explore-running-server.md) | See the files, row versions, vacuum, and processes of a running PostgreSQL 18 server for yourself. |

Tutorials for the Google Cloud learning paths are grouped by path and stage: [Google Cloud tutorials](tutorials/gcp/README.md).

Tutorials for the Supabase learning path are grouped by stage: [Supabase tutorials](tutorials/supabase/README.md).

### Explanations

| Level | Document | About |
|---|---|---|
| Beginner | [PostgreSQL architecture: an overview](explanations/postgresql-architecture.md) | A first look at the processes, memory, and files of PostgreSQL 18, and what happens when you read and write data. |
| Intermediate | [Processes and memory in PostgreSQL](explanations/postgresql-processes-and-memory.md) | How PostgreSQL 18 uses processes and memory to serve connections and run queries. |
| Intermediate | [Row versions and vacuum in PostgreSQL](explanations/postgresql-mvcc-and-vacuum.md) | Why PostgreSQL 18 keeps several versions of a row, and how vacuum cleans them up. |
| Intermediate | [The write-ahead log and checkpoints in PostgreSQL](explanations/postgresql-wal-and-checkpoints.md) | How the write-ahead log and checkpoints in PostgreSQL 18 protect data and make replication possible. |
| Advanced | [Storage internals of PostgreSQL](explanations/postgresql-storage-internals.md) | How PostgreSQL 18 lays out tables on disk, and how this affects updates, large values, and transaction ID wraparound. |
| Advanced | [Asynchronous I/O in PostgreSQL](explanations/postgresql-asynchronous-io.md) | What asynchronous I/O in PostgreSQL 18 does, which workloads benefit, and how to choose an I/O method. |

### How-to

| Level | Document | About |
|---|---|---|
| Intermediate | [Resolve blocking sessions in PostgreSQL](how-to/postgresql-resolve-blocking-sessions.md) | Find and safely end sessions that block others in PostgreSQL 18, and prevent a repeat. |
| Intermediate | [Control table bloat in PostgreSQL](how-to/postgresql-control-table-bloat.md) | Find out why dead tuples accumulate in PostgreSQL 18, remove the cause, and vacuum the table. |
| Intermediate | [Diagnose WAL growth in PostgreSQL](how-to/postgresql-diagnose-wal-growth.md) | Find out what fills pg_wal or causes frequent checkpoints in PostgreSQL 18. |
| Intermediate | [Size memory and connections in PostgreSQL](how-to/postgresql-size-memory-and-connections.md) | Choose, apply, and verify memory and connection settings for a dedicated PostgreSQL 18 server. |
| Advanced | [Tune autovacuum in PostgreSQL](how-to/postgresql-tune-autovacuum.md) | Make autovacuum run earlier or faster in PostgreSQL 18, for one busy table or the whole server. |
| Advanced | [Reclaim table space in PostgreSQL](how-to/postgresql-reclaim-table-space.md) | Shrink a bloated table or index in PostgreSQL 18 and return the space to the operating system. |
| Advanced | [Tune WAL size and retention in PostgreSQL](how-to/postgresql-tune-wal-size.md) | Set max_wal_size for your workload and limit the WAL that replication slots can retain in PostgreSQL 18. |
| Advanced | [Enable huge pages for PostgreSQL](how-to/postgresql-enable-huge-pages.md) | Reserve and enable Linux huge pages for PostgreSQL 18 shared memory on RHEL. |
| Advanced | [Set up a streaming replication standby in PostgreSQL](how-to/postgresql-set-up-streaming-standby.md) | Build an asynchronous streaming replication standby for PostgreSQL 18 on RHEL, and promote it. |

### References

| Level | Document | About |
|---|---|---|
| Beginner | [PostgreSQL essential terms](references/postgresql-terms.md) | The essential PostgreSQL 18 terms for newcomers, with the main RHEL paths and commands. |
| Intermediate | [PostgreSQL operations reference](references/postgresql-operations-reference.md) | Terms, default settings, and monitoring views for operating PostgreSQL 18 day to day. |
| Advanced | [PostgreSQL internals reference](references/postgresql-internals-reference.md) | Terms, files, processes, and settings for the storage, transaction, and I/O internals of PostgreSQL 18. |
