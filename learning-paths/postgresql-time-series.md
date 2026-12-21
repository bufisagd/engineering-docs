---
description: A domain path for storing and operating sensor data, metrics, and events in PostgreSQL 18.
owner: Claude
status: draft
level: intermediate
topics: [postgresql, time-series]
last_reviewed:
---

# Time series data on PostgreSQL learning path

Time series data arrives all the time, is rarely changed, and loses value as it gets older. Examples are sensor readings, metrics, and logs. This path teaches you to keep inserts fast, remove old data cheaply, and answer questions about long periods.

It starts with built-in PostgreSQL features, because they are often enough. It then compares them with the TimescaleDB extension.

## Who this is for

DBAs who support monitoring, sensors, payments, or other systems that never stop writing.

## Prerequisites

- Stages 1 to 6 of the [PostgreSQL DBA learning path](postgresql-dba.md), or equal experience
- A mentor who reviews your work at the end of each stage

## What you will be able to do

- Design a table for constant inserts
- Partition by time, and remove old data in seconds
- Summarize data, so that reports stay fast
- Decide whether you need an extension
- Predict disk use

## The stages

| Stage | Focus | Level |
|---|---|---|
| [1](#stage-1-data-and-inserts) | Data and inserts | Intermediate |
| [2](#stage-2-partitions-and-old-data) | Partitions and old data | Intermediate |
| [3](#stage-3-questions-and-summaries) | Questions and summaries | Intermediate |
| [4](#stage-4-extension-or-not-and-operations) | Extension or not, and operations | Advanced |

> **Practice only on your own computer or VMs**, with invented data, never on shared or production servers.

## Stage 1: Data and inserts

| Topic | What to learn | Resource |
|---|---|---|
| Time | Use `timestamptz`, and understand time zones | [Date and time types](https://www.postgresql.org/docs/18/datatype-datetime.html) |
| Fast loading | Many rows at once, with `COPY` or long inserts | [COPY](https://www.postgresql.org/docs/18/sql-copy.html), [Populating a database](https://www.postgresql.org/docs/18/populate.html) |
| Row size | Column types and order change the size of the table | [Storage internals](../knowledge/explanations/postgresql/storage-internals.md) |
| Late and double data | Devices send data twice, or days later | [INSERT ... ON CONFLICT](https://www.postgresql.org/docs/18/sql-insert.html) |

**Practice:** create readings for 1,000 sensors, one per minute, for 30 days. Compare single inserts, inserts of 1,000 rows, and `COPY`.

**You are done when** you can show the speed of each method, and sending the same data twice changes nothing.

## Stage 2: Partitions and old data

Deleting millions of rows is slow and leaves bloat. Removing a partition takes moments.

| Topic | What to learn | Resource |
|---|---|---|
| Partitions | Split by day, week, or month | [Partitioning](https://www.postgresql.org/docs/18/ddl-partitioning.html) |
| Automation | Create new partitions and remove old ones | [pg_partman](https://github.com/pgpartman/pg_partman), [pg_cron](https://github.com/citusdata/pg_cron) |
| Indexes | BRIN is very small, and works when rows are stored in time order | [BRIN](https://www.postgresql.org/docs/18/brin.html) |

**Practice:** partition the readings, and keep only the last 14 days automatically. Compare the size and speed of a B-tree and a BRIN index. The [example project](../projects/completed/2026-example-partition-api-request-log.md) shows how a team could record such a change.

**You are done when** old data disappears by itself, and a query for one day reads only one partition.

## Stage 3: Questions and summaries

| Topic | What to learn | Resource |
|---|---|---|
| Time groups | Average per hour, with `date_bin` or `date_trunc` | [Date and time functions](https://www.postgresql.org/docs/18/functions-datetime.html) |
| Changes over time | Compare each value with the one before | [Window functions](https://www.postgresql.org/docs/18/tutorial-window.html) |
| Summaries | Keep hourly totals for years, and raw data for weeks | [Materialized views](https://www.postgresql.org/docs/18/rules-materializedviews.html), [REFRESH](https://www.postgresql.org/docs/18/sql-refreshmaterializedview.html) |

**Practice:** build an hourly summary that updates every ten minutes. Then send readings that are two days late.

**You are done when** a report over one year of summaries is fast, and the late readings appear in the totals.

## Stage 4: Extension or not, and operations

| Topic | What to learn | Resource |
|---|---|---|
| TimescaleDB | Automatic partitions, compression, and summaries that update themselves | [First hypertable](https://www.tigerdata.com/docs/build/how-to/your-first-hypertable), [Continuous aggregates](https://www.tigerdata.com/docs/build/continuous-aggregates/create-a-continuous-aggregate) |
| License | Compression and continuous aggregates need the Community Edition. Other cloud providers may not offer it. | [Compare editions](https://www.tigerdata.com/docs/get-started/choose-your-path/timescaledb-editions) |
| Vacuum and WAL | Constant inserts need attention too | [Tune autovacuum](../knowledge/how-to/postgresql/tune-autovacuum.md), [Tune WAL size](../knowledge/how-to/postgresql/tune-wal-size.md) |
| Upgrades and recovery | One more extension to upgrade, test, and restore | [TimescaleDB upgrades](https://www.tigerdata.com/docs/deploy/self-hosted/upgrades) |

**Practice:** load the same data into TimescaleDB. Compare inserts, queries, disk use, and daily work with your own solution.

**You are done when** you can recommend one of them for a real system, with numbers, and include the license in your reasons.

## Final project

Build a small production-like system, and present it to the team:

- A system that receives data without stopping, partitioned by time
- Old data removed automatically, and summaries kept longer
- A report that stays fast over a long period
- A forecast of disk use for one year

Your mentor then stops a background job or sends a flood of late data. Find it, fix it, and write down what happened.

## Evidence of completion

Keep your work in a Git repository, **without passwords or keys**. Copy this checklist there, and let your mentor tick each item:

- [ ] Stage 1: three ways to insert compared
- [ ] Stage 2: old data removed automatically
- [ ] Stage 3: a summary that handles late data
- [ ] Stage 4: two solutions compared with numbers
- [ ] Final project: presented, and the fault resolved

## Next steps

- For reports over large amounts of data, continue with [analytics](postgresql-analytics.md)
- Combine with the [performance](postgresql-performance.md) path
