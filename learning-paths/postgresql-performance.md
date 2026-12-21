---
description: A specialization path for measuring, explaining, and improving the performance of PostgreSQL 18.
owner: Claude
status: draft
level: intermediate
topics: [postgresql, performance]
last_reviewed:
---

# PostgreSQL performance specialization

This path teaches you to find out why a database is slow, fix the cause, and prove the result. The tools are for PostgreSQL 18, but the method works for any database.

Table design and safe schema changes belong to the [data modeling and development](postgresql-data-modeling.md) path.

## Who this is for

DBAs who like to investigate problems and work with numbers.

## Prerequisites

- Stages 1 to 5 of the [PostgreSQL DBA learning path](postgresql-dba.md), or equal experience
- A test server or VM that nobody else uses, so that measurements are reliable
- A mentor who reviews your work at the end of each stage

## What you will be able to do

- Measure before and after every change
- Explain why the planner chose a plan
- Choose indexes, and remove the ones nobody needs
- Find the limit of a server: CPU, memory, disk, or locks
- Predict when a system will run out of capacity

## The stages

| Stage | Focus | Level |
|---|---|---|
| [1](#stage-1-measure-first) | Measure first | Intermediate |
| [2](#stage-2-queries-and-the-planner) | Queries and the planner | Intermediate |
| [3](#stage-3-indexes) | Indexes | Intermediate |
| [4](#stage-4-server-resources) | Server resources | Advanced |
| [5](#stage-5-scale-and-capacity) | Scale and capacity | Advanced |

> **Measure only on a test server.** Load tests can stop a shared or production system.

## Stage 1: Measure first

Change one thing at a time. Run each test several times, because one result can be luck.

| Topic | What to learn | Resource |
|---|---|---|
| Method | Check use, saturation, and errors for each resource | [The USE method](https://www.brendangregg.com/usemethod.html) |
| Load tests | Create load that resembles your real one, with your own scripts | [pgbench](https://www.postgresql.org/docs/18/pgbench.html) |
| Where time goes | The costliest queries, and what sessions wait for | [pg_stat_statements](https://www.postgresql.org/docs/18/pgstatstatements.html), [Monitoring statistics](https://www.postgresql.org/docs/18/monitoring-stats.html) |
| Logs | A report of slow queries, locks, and checkpoints | [pgBadger](https://github.com/darold/pgbadger) |

**Practice:** write a `pgbench` script with three queries from a real application. Record a baseline: queries per second, response time, CPU, and disk use.

**You are done when** you can repeat the test and get nearly the same numbers.

## Stage 2: Queries and the planner

| Topic | What to learn | Resource |
|---|---|---|
| Plans | Compare estimated and actual rows, and read `BUFFERS` | [Using EXPLAIN](https://www.postgresql.org/docs/18/using-explain.html), [Plan viewer](https://explain.dalibo.com/) |
| Statistics | Most bad plans start with a wrong row estimate | [Planner statistics](https://www.postgresql.org/docs/18/planner-stats.html), [CREATE STATISTICS](https://www.postgresql.org/docs/18/sql-createstatistics.html) |
| Planner settings | Costs, and parallel queries | [Query planning](https://www.postgresql.org/docs/18/runtime-config-query.html), [Parallel query](https://www.postgresql.org/docs/18/parallel-query.html) |
| Plans from production | Log the plans of slow queries | [auto_explain](https://www.postgresql.org/docs/18/auto-explain.html) |

**Practice:** create a table with two columns that depend on each other, such as city and country. Find the wrong estimate, and fix it with extended statistics.

**You are done when** you can show the estimate before and after, and explain why the plan changed.

## Stage 3: Indexes

Each index makes writes slower and uses space. Every index needs a reason.

| Topic | What to learn | Resource |
|---|---|---|
| Theory | How an index finds rows | [Use The Index, Luke](https://use-the-index-luke.com/) |
| Types | B-tree, GIN, GiST, BRIN | [Index types](https://www.postgresql.org/docs/18/indexes-types.html) |
| Design | Column order, partial indexes, and index-only scans | [Multicolumn](https://www.postgresql.org/docs/18/indexes-multicolumn.html), [Partial](https://www.postgresql.org/docs/18/indexes-partial.html), [Index-only scans](https://www.postgresql.org/docs/18/indexes-index-only-scans.html) |
| Test an idea | Try an index without building it | [HypoPG](https://hypopg.readthedocs.io/en/rel1_stable/) |

**Practice:** improve five slow queries with no more than three new indexes. Then find an index that nothing uses, and measure writes with and without it.

**You are done when** you can defend each index with a number.

## Stage 4: Server resources

| Topic | What to learn | Resource |
|---|---|---|
| Memory | `shared_buffers`, `work_mem`, and huge pages | [Size memory and connections](../knowledge/how-to/postgresql-size-memory-and-connections.md), [Enable huge pages](../knowledge/how-to/postgresql-enable-huge-pages.md) |
| Disk | Measure the disk itself, then how PostgreSQL uses it | [fio](https://fio.readthedocs.io/en/latest/), [Asynchronous I/O](../knowledge/explanations/postgresql-asynchronous-io.md) |
| WAL and checkpoints | Avoid checkpoints that come too often | [Tune WAL size](../knowledge/how-to/postgresql-tune-wal-size.md) |
| Vacuum | Keep up with a busy table | [Tune autovacuum](../knowledge/how-to/postgresql-tune-autovacuum.md), [Reclaim table space](../knowledge/how-to/postgresql-reclaim-table-space.md) |

**Practice:** start with default settings and your baseline load. Find the first bottleneck, remove it, and measure again. Repeat until the hardware is the limit.

**You are done when** you have a table of changes and results, and you removed every change that did not help.

## Stage 5: Scale and capacity

| Topic | What to learn | Resource |
|---|---|---|
| Connections | Many clients, few server processes | [PgBouncer features](https://www.pgbouncer.org/features.html), [PgBouncer settings](https://www.pgbouncer.org/config.html) |
| Locks | Waiting looks like slowness, but the CPU is idle | [Explicit locking](https://www.postgresql.org/docs/18/explicit-locking.html), [Resolve blocking sessions](../knowledge/how-to/postgresql-resolve-blocking-sessions.md) |
| Large tables | When partitioning helps, and when it does not | [Partitioning](https://www.postgresql.org/docs/18/ddl-partitioning.html) |
| Reads on replicas | Delay, and cancelled queries | [Hot standby](https://www.postgresql.org/docs/18/hot-standby.html) |

**Practice:** find the number of clients at which your server stops getting faster. Add PgBouncer, and test again. Then estimate when data growth will reach the limit.

**You are done when** you can show the curve, and recommend what to do before the limit is reached.

## Final project

Build a small production-like system, and present it to the team:

- A baseline, the causes you found, and the effect of each change
- At least one improvement that needed no new hardware
- A list of changes that did not help, and why
- A capacity forecast for the next 12 months

Your mentor then makes the system slow without telling you how. Find the cause, fix it, and write down what happened.

## Evidence of completion

Keep your work in a Git repository, **without passwords or keys**. Copy this checklist there, and let your mentor tick each item:

- [ ] Stage 1: a repeatable baseline
- [ ] Stage 2: a wrong estimate fixed
- [ ] Stage 3: five queries improved, and an unused index found
- [ ] Stage 4: a table of changes and results
- [ ] Stage 5: a capacity limit, and a forecast
- [ ] Final project: presented, and the fault resolved

## Next steps

- Combine with [data modeling and development](postgresql-data-modeling.md). Many performance problems start in the design.
- Share a real case with the team in [`projects/`](../projects/README.md)
