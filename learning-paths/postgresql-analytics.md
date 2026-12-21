---
description: A domain path for running reports and analysis on PostgreSQL 18, and knowing when to use another system.
owner: Claude
status: draft
level: intermediate
topics: [postgresql, analytics]
last_reviewed:
---

# Analytics on PostgreSQL learning path

Reports read many rows and few columns. Applications do the opposite. When both use the same server, they disturb each other. This path teaches you to run reports on PostgreSQL without slowing the application down, and to recognize when another system is better.

## Who this is for

DBAs who support reports, dashboards, or a small data warehouse.

## Prerequisites

- Stages 1 to 6 of the [PostgreSQL DBA learning path](postgresql-dba.md), or equal experience
- A mentor who reviews your work at the end of each stage

## What you will be able to do

- Separate reports from the application
- Design tables for reporting
- Make large queries faster
- Keep report data fresh and correct
- Explain when PostgreSQL is no longer the right tool

## The stages

| Stage | Focus | Level |
|---|---|---|
| [1](#stage-1-protect-the-application) | Protect the application | Intermediate |
| [2](#stage-2-design-for-reports) | Design for reports | Intermediate |
| [3](#stage-3-faster-reports) | Faster reports | Intermediate |
| [4](#stage-4-data-pipelines-and-the-next-step) | Data pipelines, and the next step | Advanced |

> **Practice only on your own computer or VMs**, with invented data, never on shared or production servers.

## Stage 1: Protect the application

| Topic | What to learn | Resource |
|---|---|---|
| Limits | Time limits, memory, and connections for report users | [Client settings](https://www.postgresql.org/docs/18/runtime-config-client.html), [ALTER ROLE](https://www.postgresql.org/docs/18/sql-alterrole.html) |
| A separate server | Run reports on a replica. Long queries can be cancelled, or delay replication. | [Hot standby](https://www.postgresql.org/docs/18/hot-standby.html) |
| Selected tables | Copy only what reports need | [Logical replication](https://www.postgresql.org/docs/18/logical-replication.html) |

**Practice:** run `pgbench` and a heavy report on the same server, and measure both. Then move the report to a replica.

**You are done when** you can show how much the report slowed the application, and what still goes wrong on the replica.

## Stage 2: Design for reports

| Topic | What to learn | Resource |
|---|---|---|
| Facts and dimensions | The star schema: one table of events, with tables that describe them | [Dimensional modeling](https://www.kimballgroup.com/data-warehouse-business-intelligence-resources/kimball-techniques/dimensional-modeling-techniques/) |
| SQL for analysis | Window functions, `GROUPING SETS`, and `ROLLUP` | [Window functions](https://www.postgresql.org/docs/18/tutorial-window.html), [Table expressions](https://www.postgresql.org/docs/18/queries-table-expressions.html) |
| Practice data | A large, public set of taxi trips | [NYC taxi trips](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page) |

**Practice:** load several months of taxi trips. The files are in Parquet format, so finding a way to load them is part of the exercise. Build a star schema, and answer five business questions.

**You are done when** a colleague can write a sixth question without asking you how the tables fit together.

## Stage 3: Faster reports

| Topic | What to learn | Resource |
|---|---|---|
| Parallel queries | Let several processes work on one query | [Parallel query](https://www.postgresql.org/docs/18/parallel-query.html) |
| Memory | More `work_mem` for report users only | [Size memory and connections](../knowledge/how-to/postgresql-size-memory-and-connections.md) |
| Prepared results | Materialized views, refreshed on a schedule | [Materialized views](https://www.postgresql.org/docs/18/rules-materializedviews.html), [REFRESH](https://www.postgresql.org/docs/18/sql-refreshmaterializedview.html) |
| Column storage | Reads only the columns it needs. DuckDB can run inside PostgreSQL or beside it. | [pg_duckdb](https://github.com/duckdb/pg_duckdb), [DuckDB](https://duckdb.org/docs/) |

**Practice:** improve your five queries with built-in features first. Then run the same queries with DuckDB, and compare.

**You are done when** you have a table of times for each method, and can say what each one costs in extra work.

## Stage 4: Data pipelines, and the next step

| Topic | What to learn | Resource |
|---|---|---|
| Transformations | Keep them in Git, and test the results | [dbt](https://docs.getdbt.com/docs/introduction), [Data tests](https://docs.getdbt.com/docs/build/data-tests) |
| Continuous changes | Send changes to another system. A stopped reader can fill the disk with WAL. | [Debezium for PostgreSQL](https://debezium.io/documentation/reference/stable/connectors/postgresql.html), [Diagnose WAL growth](../knowledge/how-to/postgresql-diagnose-wal-growth.md) |
| Several servers | Spread PostgreSQL tables over many servers | [Citus](https://docs.citusdata.com/en/stable/) |
| Other systems | Analytics databases, and the services in your cloud | [ClickHouse](https://clickhouse.com/docs), [AWS](aws-data-engineer.md), [Google Cloud](gcp-data-engineer.md), [Alibaba Cloud](alibaba-cloud-data-engineer.md) |

**Practice:** build your reporting tables with dbt, and add tests for missing and double rows. Then write one page: at what size, or with how many users, should this move to another system?

**You are done when** a test stops wrong data before it reaches a report, and your mentor agrees with the limits you chose.

## Final project

Build a small production-like system, and present it to the team:

- A reporting database that does not disturb the application
- A star schema, with tested transformations in Git
- A dashboard or report that shows how fresh its data is
- A written limit for when to move to another system

Your mentor then delays the data or adds double rows. Your tests must find the problem before a user does. Fix it, and write down what happened.

## Evidence of completion

Keep your work in a Git repository, **without passwords or keys**. Copy this checklist there, and let your mentor tick each item:

- [ ] Stage 1: the effect of a report measured
- [ ] Stage 2: five questions answered
- [ ] Stage 3: three methods compared
- [ ] Stage 4: tested data, and a written limit
- [ ] Final project: presented, and the fault resolved

## Next steps

- For data that arrives all the time, see [time series](postgresql-time-series.md)
- Learn to design tables in the [data modeling and development](postgresql-data-modeling.md) path
