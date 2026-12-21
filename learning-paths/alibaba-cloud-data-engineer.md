---
description: A role path for building and running data pipelines on Alibaba Cloud, from OSS and MaxCompute to streaming, DataWorks, quality, and operations.
owner: Claude
status: draft
level: intermediate
topics: [alibaba-cloud, analytics]
last_reviewed:
---

# Alibaba Cloud for data engineers learning path

This path teaches you to build data pipelines on Alibaba Cloud. You will store data in OSS and MaxCompute, bring it in by batch, streaming, and change data capture (CDC), transform and test it in DataWorks, protect it, and keep the pipelines running.

It is a role path in the Alibaba Cloud series. It builds on [Alibaba Cloud foundations](alibaba-cloud-foundations.md), and doesn't repeat it. The [data architect path](alibaba-cloud-data-architect.md) continues where this one ends.

## Who this is for

Data engineers, analytics engineers, and database engineers who build pipelines and warehouses, and who are new to Alibaba Cloud's data services.

## Prerequisites

- The [Alibaba Cloud foundations learning path](alibaba-cloud-foundations.md), or equal experience with accounts, RAM, networks, CloudMonitor, and Terraform
- Good SQL, and the ideas in stage 2 of the [Analytics learning path](postgresql-analytics.md): fact and dimension tables, and why reports need a different design
- Basic Python, enough to read and change a short pipeline
- Git, for pipelines that are reviewed and versioned
- An Alibaba Cloud account for testing
- A mentor who reviews your work at the end of each stage

## What you will be able to do

- Store data in the right format and place, in OSS or in MaxCompute
- Design MaxCompute tables that are fast and cheap to query
- Build batch, streaming, and CDC pipelines, and choose between them
- Transform data with tested, scheduled SQL in DataWorks
- Check data quality, and protect sensitive columns and rows
- Monitor pipelines, control their cost, and recover from failures

## The stages

| Stage | Focus | Level |
|---|---|---|
| [1](#stage-1-storage-and-the-data-lake) | Storage and the data lake | Beginner |
| [2](#stage-2-maxcompute-as-the-warehouse) | MaxCompute as the warehouse | Intermediate |
| [3](#stage-3-batch-ingestion) | Batch ingestion | Intermediate |
| [4](#stage-4-streaming-and-change-data-capture) | Streaming and change data capture | Advanced |
| [5](#stage-5-transformation-and-orchestration) | Transformation and orchestration | Intermediate |
| [6](#stage-6-data-quality-and-protection) | Data quality and protection | Advanced |
| [7](#stage-7-serving-data-and-machine-learning) | Serving data and machine learning | Intermediate |
| [8](#stage-8-running-pipelines-in-production) | Running pipelines in production | Advanced |

> **Cloud resources cost money while they exist, even when nobody uses them.** Use a test account, set a budget alert first, and delete everything at the end of each practice. Flink deployments, Kafka instances, Hologres instances, and DTS tasks cost money every hour. Pay-as-you-go MaxCompute charges for the data each query reads: check the cost estimate before you run a large query.

## Stage 1: Storage and the data lake

| Topic | What to learn | Resource |
|---|---|---|
| Buckets for data | Storage classes and lifecycle rules for raw data. The basics are in the [foundations path](alibaba-cloud-foundations.md#stage-4-compute-and-storage-basics). | [Object Storage Service](https://www.alibabacloud.com/help/en/oss/) |
| File formats | Why Parquet and ORC beat CSV and JSON for analytics | [Create an OSS external table](https://www.alibabacloud.com/help/en/maxcompute/user-guide/create-an-oss-external-table) |
| Catalog | One metadata catalog for files in the lake, shared by several engines | [Data Lake Formation](https://www.alibabacloud.com/help/en/dlf) |
| Open table formats | Apache Paimon and Iceberg add tables, schema changes, and time travel to files in a bucket | [Apache Paimon](https://paimon.apache.org/docs/master/), [Apache Iceberg](https://iceberg.apache.org/docs/latest/) |
| Query in place | Query files in OSS from MaxCompute without loading them | [Create an OSS external table](https://www.alibabacloud.com/help/en/maxcompute/user-guide/create-an-oss-external-table) |
| Lakehouse | How MaxCompute and the lake work together | [MaxCompute](https://www.alibabacloud.com/help/en/maxcompute) |

**Practice:** load the same public dataset into OSS as CSV and as Parquet. Query both from MaxCompute as external tables, and compare the data read and the cost estimate. Add a lifecycle rule to the raw zone.

**You are done when** you can explain the difference in data read, and say which data you would keep as files and which you would load into MaxCompute tables.

## Stage 2: MaxCompute as the warehouse

MaxCompute charges for compute, by the data each query reads or by reserved compute units, and for storage. Good design keeps both low, and it also makes queries faster.

| Topic | What to learn | Resource |
|---|---|---|
| Architecture | Projects, tables, and how storage and compute are separate | [MaxCompute](https://www.alibabacloud.com/help/en/maxcompute) |
| Pricing | Pay-as-you-go compared with subscription compute units | [Billable items and billing methods](https://www.alibabacloud.com/help/en/maxcompute/product-overview/billable-items-and-billing-methods) |
| Partitions | Split a table by date, so queries read only the days they need | [Partitions](https://www.alibabacloud.com/help/en/maxcompute/user-guide/partition) |
| Clustering | Sort and bucket data inside a partition by the columns you filter and join on | [Hash clustering](https://www.alibabacloud.com/help/en/maxcompute/user-guide/hash-clustering), [Range clustering](https://www.alibabacloud.com/help/en/maxcompute/user-guide/range-clustering) |
| Lifecycle | Tables and partitions that delete themselves after a number of days | [Lifecycle](https://www.alibabacloud.com/help/en/maxcompute/user-guide/lifecycle) |
| Precomputed results | Materialized views, and when a normal table is better | [Materialized views](https://www.alibabacloud.com/help/en/maxcompute/user-guide/materialized-view-operations) |
| Query cost | Find expensive jobs in the information schema | [Information schema](https://www.alibabacloud.com/help/en/maxcompute/user-guide/information-schema) |
| Interactive queries | Hologres for dashboards that need answers in under a second | [Hologres](https://www.alibabacloud.com/help/en/hologres) |

**Practice:** design a star schema for online sales, with an orders fact table and customer, product, and date dimensions. Build it twice: once unpartitioned, and once partitioned by order date and hash-clustered by customer. Run the same five report queries on both.

**You are done when** you can show the data read and the time for each query on both designs, and explain the difference.

## Stage 3: Batch ingestion

Most data still arrives in batches. Batch pipelines are cheap and easy to rerun, so start here.

| Topic | What to learn | Resource |
|---|---|---|
| Data Integration | Copy data from databases, files, and other clouds on a schedule | [DataWorks Data Integration](https://www.alibabacloud.com/help/en/dataworks/user-guide/data-integration) |
| Bulk uploads | Upload and download files with Tunnel | [Tunnel commands](https://www.alibabacloud.com/help/en/maxcompute/user-guide/tunnel-commands) |
| Loading from OSS | Create tables over files, then insert into managed tables | [Create an OSS external table](https://www.alibabacloud.com/help/en/maxcompute/user-guide/create-an-oss-external-table) |
| Event-driven loads | Start a job when a file arrives | [EventBridge](https://www.alibabacloud.com/help/en/eventbridge) |
| Spark | When you already have Spark jobs, or need Spark libraries | [E-MapReduce](https://www.alibabacloud.com/help/en/emr), [EMR Serverless Spark](https://www.alibabacloud.com/help/en/emr/emr-serverless-spark) |

**Practice:** build a pipeline that loads each day's Parquet files from the raw bucket into a partition of a MaxCompute table. Then add a column to the source files, and make the pipeline accept it.

**You are done when** a new day appears in MaxCompute on schedule, loading the same day twice does not create duplicates, and the new column arrives without a manual change.

## Stage 4: Streaming and change data capture

Ask three questions about every source: how fresh the data must be, how much arrives, and whether rows are changed or deleted later. The answers choose the tool.

| Topic | What to learn | Resource |
|---|---|---|
| Messaging | Managed Apache Kafka: topics, partitions, consumer groups, and at-least-once delivery | [ApsaraMQ for Kafka](https://www.alibabacloud.com/help/en/apsaramq-for-kafka) |
| Data hub | A stream service built for analytics on Alibaba Cloud | [DataHub](https://www.alibabacloud.com/help/en/datahub) |
| Stream processing | Windows, late data, and exactly-once processing with Apache Flink | [Realtime Compute for Apache Flink](https://www.alibabacloud.com/help/en/flink) |
| Change data capture | Copy every insert, update, and delete from a database | [Realtime Compute for Apache Flink](https://www.alibabacloud.com/help/en/flink), [Data Transmission Service](https://www.alibabacloud.com/help/en/dts) |
| Real-time serving | Write streams into Hologres for live dashboards | [Hologres](https://www.alibabacloud.com/help/en/hologres) |
| The source side | A replication slot keeps WAL on the source until it is read. A stopped task can fill the disk. | [Data Transmission Service](https://www.alibabacloud.com/help/en/dts) |

**Practice:** build two pipelines. First, stream invented click events through ApsaraMQ for Kafka and Flink, counting clicks per page per minute into Hologres. Second, copy an ApsaraDB RDS for PostgreSQL table into MaxCompute with DTS or Flink CDC, then update and delete rows in the source.

**You are done when** both pipelines run, duplicate events are counted once, the updates and deletes appear in the warehouse, and you can say how many seconds or minutes behind the source each one is. Stop the pipelines and check that no replication slot is left behind.

## Stage 5: Transformation and orchestration

DataWorks is the center of most data platforms on Alibaba Cloud. It holds the code, the schedule, the dependencies, and the operations view in one place.

| Topic | What to learn | Resource |
|---|---|---|
| Development | Nodes, workflows, and dependencies in Data Studio | [DataWorks](https://www.alibabacloud.com/help/en/dataworks) |
| Environments | Separate development and production, with code review before release | [Basic and standard workspaces](https://www.alibabacloud.com/help/en/dataworks/user-guide/differences-between-workspaces-in-basic-mode-and-workspaces-in-standard-mode) |
| Idempotent loads | `INSERT OVERWRITE` a partition, so a job that runs twice gives the same result | [INSERT OVERWRITE](https://www.alibabacloud.com/help/en/maxcompute/user-guide/insert-or-update-data-into-a-table-or-a-static-partition) |
| Updates | Tables that accept updates and `MERGE` for CDC data | [Delta tables](https://www.alibabacloud.com/help/en/maxcompute/user-guide/delta-table-overview), [MERGE INTO](https://www.alibabacloud.com/help/en/maxcompute/user-guide/merge-into) |
| Slowly changing dimensions | Keep the history of a customer's address, not just the latest value | [Kimball dimensional modeling techniques](https://www.kimballgroup.com/data-warehouse-business-intelligence-resources/kimball-techniques/dimensional-modeling-techniques/) |
| Modeling | Define layers, dimensions, and metrics once, in the tool | [DataWorks Data Modeling](https://www.alibabacloud.com/help/en/dataworks/user-guide/data-modeling-overview) |
| Other workflows | Serverless workflows for steps outside DataWorks | [Serverless Workflow](https://www.alibabacloud.com/help/en/serverless-workflow) |

**Practice:** in DataWorks, turn the raw CDC table from stage 4 into a cleaned table and a customer dimension that keeps history. Make the fact table load one partition per day with `INSERT OVERWRITE`. Run it twice in a row. Make the load from stage 3 a dependency, and release the workflow from development to production through review.

**You are done when** the second run changes nothing, a failed upstream node stops the nodes after it, and you can explain why development and production are separate.

## Stage 6: Data quality and protection

You will build the controls here. Deciding the company-wide rules is part of the [data architect path](alibaba-cloud-data-architect.md).

| Topic | What to learn | Resource |
|---|---|---|
| Catalog and lineage | Find tables, describe them, and see which nodes read and write them | [DataWorks Data Map](https://www.alibabacloud.com/help/en/dataworks/user-guide/data-map) |
| Quality | Rules that check row counts, nulls, and valid values, and stop the workflow when they fail | [DataWorks Data Quality](https://www.alibabacloud.com/help/en/dataworks/user-guide/data-quality) |
| Column access | Labels on sensitive columns, and who may read each level | [Label-based access control](https://www.alibabacloud.com/help/en/maxcompute/user-guide/label-based-access-control) |
| Masking | Show masked values to some users | [Dynamic data masking](https://www.alibabacloud.com/help/en/maxcompute/user-guide/dynamic-data-masking), [Data Security Guard](https://www.alibabacloud.com/help/en/dataworks/user-guide/data-security-guard) |
| Row access | Each team sees only its own region's rows | [Row-level access control](https://www.alibabacloud.com/help/en/maxcompute/user-guide/row-level-access-control) |
| Finding personal data | Scan for names, phone numbers, and ID numbers you did not know you had | [Data Security Center](https://www.alibabacloud.com/help/en/dsc/) |

**Practice:** add a customer email column to the warehouse. Mask it so that analysts see a partial value and one group sees the real value. Add a row-level policy by region, and make sure your pipeline's account still sees every row. Add a quality rule that blocks the workflow when the orders table is empty, and find the lineage of one report table.

**You are done when** you can log in as an analyst and show the masked email and the filtered rows, the pipeline still runs, and a failed quality rule stops the workflow and sends an alert.

## Stage 7: Serving data and machine learning

| Topic | What to learn | Resource |
|---|---|---|
| Dashboards | Datasets, a shared definition of measures, and reports | [Quick BI](https://www.alibabacloud.com/help/en/quick-bi) |
| Fast dashboards | Serve dashboards from Hologres, directly over MaxCompute tables or as copies | [Hologres](https://www.alibabacloud.com/help/en/hologres) |
| Sharing data | Share tables with other projects without copying them | [Packages for cross-project access](https://www.alibabacloud.com/help/en/maxcompute/user-guide/cross-project-resource-access-based-on-packages) |
| Serving applications | Publish query results as APIs for applications | [DataWorks](https://www.alibabacloud.com/help/en/dataworks) |
| Vector search | Find similar items using embeddings | [Vector search in Hologres](https://www.alibabacloud.com/help/en/hologres/user-guide/vector-processing-based-on-proxima) |
| Platform for ML | Where PAI fits, and where the data engineer's job ends | [Platform for AI (PAI)](https://www.alibabacloud.com/help/en/pai) |

**Practice:** build a Quick BI dashboard on the curated tables from stage 5. Share one curated table with a second project through a package. Publish one metric as an API with DataService Studio.

**You are done when** the second project can query the shared table without a copy, and the dashboard and the API respect the access rules from stage 6.

## Stage 8: Running pipelines in production

A pipeline that works once is a prototype. A production pipeline tells you when it breaks, can be rerun safely, and costs what you expect.

| Topic | What to learn | Resource |
|---|---|---|
| Pipeline monitoring | Instance status, failed nodes, and dependencies | [DataWorks](https://www.alibabacloud.com/help/en/dataworks) |
| Freshness alerts | Alert when a node fails or a baseline will be missed | [DataWorks](https://www.alibabacloud.com/help/en/dataworks) |
| CI/CD | Code review and release from development to production | [Basic and standard workspaces](https://www.alibabacloud.com/help/en/dataworks/user-guide/differences-between-workspaces-in-basic-mode-and-workspaces-in-standard-mode) |
| Backfills | Rerun a past date range, in order, without duplicates | [DataWorks](https://www.alibabacloud.com/help/en/dataworks) |
| Cost control | Compute quotas, cost analysis, and table lifecycles | [MaxCompute](https://www.alibabacloud.com/help/en/maxcompute), [Cost management](https://www.alibabacloud.com/help/en/maxcompute/user-guide/cost-management) |
| Recovery | Restore a dropped or overwritten table, and rerun from the raw layer | [Backup and restoration](https://www.alibabacloud.com/help/en/maxcompute/user-guide/backup-and-restoration), [Delta tables](https://www.alibabacloud.com/help/en/maxcompute/user-guide/delta-table-overview) |
| Infrastructure | Projects, buckets, and access from Terraform. The basics are in the [foundations path](alibaba-cloud-foundations.md#stage-7-infrastructure-as-code). | [Alibaba Cloud provider](https://registry.terraform.io/providers/aliyun/alicloud/latest/docs) |

**Practice:** add a baseline alert and a failure alert to the workflows from stages 3 to 5. Then overwrite a day of data in the curated table by mistake, and recover it twice: once with backup and restoration, and once with a backfill from the raw layer.

**You are done when** both alerts fired in a test, a change could not reach production without review, and both recoveries gave the same row counts.

## Final project

Build a small data platform for an invented shop, and present it to the team:

- Raw, cleaned, and curated layers, in OSS and MaxCompute
- A daily batch load of supplier files, a stream of click events through Kafka and Flink, and CDC from an ApsaraDB RDS orders database
- Transformations in DataWorks, released from development to production through review, with quality rules
- Partitioned and clustered tables, with the cost of the main reports measured
- Masked personal data, row-level access, and lineage
- A Quick BI dashboard on the curated layer
- Failure and baseline alerts, and a cost estimate for one month
- Everything that Terraform supports created with Terraform, with no keys or passwords in the code

Your mentor then breaks something without warning, such as a source file with a changed schema or a stopped stream. Find it, fix it, backfill the missing data, and write down what happened. Release everything afterwards.

## Evidence of completion

Keep your work in a Git repository, **without passwords, keys, or account numbers**. Copy this checklist there, and let your mentor tick each item:

- [ ] Stage 1: CSV and Parquet compared, and a lifecycle rule
- [ ] Stage 2: a star schema measured before and after partitioning and clustering
- [ ] Stage 3: a scheduled batch load that handles reruns and new columns
- [ ] Stage 4: a streaming pipeline and a CDC pipeline, with their delay measured
- [ ] Stage 5: rerunnable DataWorks workflows, released through review
- [ ] Stage 6: masked columns, row-level access, a blocking quality rule, and lineage
- [ ] Stage 7: a dashboard, a shared table, and a published API
- [ ] Stage 8: tested alerts, and a recovery done two ways
- [ ] Final project: presented, the fault fixed and backfilled, and everything released

## Next steps

- Prepare for a big data certification from [Alibaba Cloud Academy](https://edu.alibabacloud.com/certification)
- Move on to design decisions in the [data architect path](alibaba-cloud-data-architect.md)
- Learn the databases your pipelines read from in the [database engineer path](alibaba-cloud-database-engineer.md)
- The same stages exist for [Google Cloud](gcp-data-engineer.md) and [AWS](aws-data-engineer.md)
