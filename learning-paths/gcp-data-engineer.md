---
description: A role path for building and running data pipelines on Google Cloud, from Cloud Storage and BigQuery to streaming, transformation, quality, and operations.
owner: Claude
status: draft
level: intermediate
topics: [gcp, analytics]
last_reviewed:
---

# Google Cloud for data engineers learning path

This path teaches you to build data pipelines on Google Cloud. You will store data in Cloud Storage and BigQuery, bring it in by batch, streaming, and change data capture (CDC), transform and test it, protect it, and keep the pipelines running.

It is a role path in the Google Cloud series. It builds on [Google Cloud foundations](gcp-foundations.md), and doesn't repeat it. The [data architect path](gcp-data-architect.md) continues where this one ends.

## Who this is for

Data engineers, analytics engineers, and database engineers who build pipelines and warehouses, and who are new to Google Cloud's data services.

## Prerequisites

- The [Google Cloud foundations learning path](gcp-foundations.md), or equal experience with projects, IAM, networks, monitoring, and Terraform
- Good SQL, and the ideas in stage 2 of the [Analytics learning path](postgresql-analytics.md): fact and dimension tables, and why reports need a different design
- Basic Python, enough to read and change a short pipeline
- Git, for pipelines that are reviewed and versioned
- A Google Cloud project for testing, with billing enabled
- A mentor who reviews your work at the end of each stage

## What you will be able to do

- Store data in the right format and place, in a bucket or in BigQuery
- Design BigQuery tables that are fast and cheap to query
- Build batch, streaming, and CDC pipelines, and choose between them
- Transform data with tested, version-controlled SQL, and orchestrate the steps
- Check data quality, and protect sensitive columns and rows
- Monitor pipelines, control their cost, and recover from failures

## The stages

| Stage | Focus | Level |
|---|---|---|
| [1](#stage-1-storage-and-the-data-lake) | Storage and the data lake | Beginner |
| [2](#stage-2-bigquery-as-the-warehouse) | BigQuery as the warehouse | Intermediate |
| [3](#stage-3-batch-ingestion) | Batch ingestion | Intermediate |
| [4](#stage-4-streaming-and-change-data-capture) | Streaming and change data capture | Advanced |
| [5](#stage-5-transformation-and-orchestration) | Transformation and orchestration | Intermediate |
| [6](#stage-6-data-quality-and-protection) | Data quality and protection | Advanced |
| [7](#stage-7-serving-data-and-machine-learning) | Serving data and machine learning | Intermediate |
| [8](#stage-8-running-pipelines-in-production) | Running pipelines in production | Advanced |

> **Cloud resources cost money while they exist, even when nobody uses them.** Use a test project, set a budget alert first, and delete everything at the end of each practice. Streaming jobs, Composer environments, and Datastream streams cost money every hour. A careless BigQuery query can also scan terabytes in one run. Set a [custom query quota](https://docs.cloud.google.com/bigquery/docs/custom-quotas) before you start stage 2.

## Stage 1: Storage and the data lake

| Topic | What to learn | Resource |
|---|---|---|
| Buckets for data | Locations, storage classes, and lifecycle rules for raw data. The basics are in the [foundations path](gcp-foundations.md#stage-4-compute-and-storage-basics). | [Storage classes](https://docs.cloud.google.com/storage/docs/storage-classes) |
| File formats | Why Parquet and Avro beat CSV and JSON for analytics | [Load Parquet data](https://docs.cloud.google.com/bigquery/docs/loading-data-cloud-storage-parquet) |
| Open table formats | Apache Iceberg adds tables, schema changes, and time travel to files in a bucket | [Apache Iceberg](https://iceberg.apache.org/docs/latest/) |
| External data | Query files in Cloud Storage from BigQuery, with the same access control as tables | [BigLake](https://docs.cloud.google.com/bigquery/docs/biglake-intro) |
| Lake layers | Raw, cleaned, and curated zones (often called bronze, silver, and gold) | [Data lake on Google Cloud](https://docs.cloud.google.com/architecture/build-a-data-lake-on-gcp) |

**Tutorials:** [Stage 1 tutorials](../knowledge/tutorials/gcp/data-engineer/README.md#stage-1-storage-and-the-data-lake) teach each topic step by step.

**Practice:** load the same public dataset into a bucket as CSV and as Parquet. Query both from BigQuery as external tables, and compare the bytes scanned. Add a lifecycle rule to the raw zone.

**You are done when** you can explain the difference in bytes scanned, and say which data you would keep as files and which you would load into BigQuery tables.

## Stage 2: BigQuery as the warehouse

BigQuery charges for data scanned or for compute capacity, and for storage. Good design keeps both low, and it also makes queries faster.

| Topic | What to learn | Resource |
|---|---|---|
| Architecture | Storage and compute are separate. What a slot is. | [BigQuery overview](https://docs.cloud.google.com/bigquery/docs/introduction) |
| Pricing | On-demand pricing compared with capacity pricing (editions and reservations) | [BigQuery pricing](https://cloud.google.com/bigquery/pricing), [Editions](https://docs.cloud.google.com/bigquery/docs/editions-intro) |
| Datasets | Location, default expiration, and access per dataset | [Datasets](https://docs.cloud.google.com/bigquery/docs/datasets-intro) |
| Partitioning | Split a table by date, so queries read only the days they need | [Partitioned tables](https://docs.cloud.google.com/bigquery/docs/partitioned-tables) |
| Clustering | Sort data inside a partition by the columns you filter on | [Clustered tables](https://docs.cloud.google.com/bigquery/docs/clustered-tables) |
| Nested data | `STRUCT` and `ARRAY` columns instead of some joins | [Nested and repeated columns](https://docs.cloud.google.com/bigquery/docs/nested-repeated) |
| Precomputed results | Materialized views, and when a normal table is better | [Materialized views](https://docs.cloud.google.com/bigquery/docs/materialized-views-intro) |
| Query cost | Estimate with a dry run, and find expensive queries with `INFORMATION_SCHEMA.JOBS` | [Control costs](https://docs.cloud.google.com/bigquery/docs/best-practices-costs), [JOBS view](https://docs.cloud.google.com/bigquery/docs/information-schema-jobs) |

**Tutorials:** [Stage 2 tutorials](../knowledge/tutorials/gcp/data-engineer/README.md#stage-2-bigquery-as-the-warehouse) teach each topic step by step.

**Practice:** design a star schema for online sales, with an orders fact table and customer, product, and date dimensions. Build it twice: once unpartitioned, and once partitioned by order date and clustered by customer. Run the same five report queries on both.

**You are done when** you can show the bytes scanned and the time for each query on both designs, and explain the difference.

## Stage 3: Batch ingestion

Most data still arrives in batches. Batch pipelines are cheap and easy to rerun, so start here.

| Topic | What to learn | Resource |
|---|---|---|
| Load jobs | Load files from Cloud Storage. Loading is free; streaming is not. | [Introduction to loading data](https://docs.cloud.google.com/bigquery/docs/loading-data) |
| Schema changes | Add columns safely when a source changes | [Modify table schemas](https://docs.cloud.google.com/bigquery/docs/managing-table-schemas) |
| SaaS and other clouds | Copy data from other systems without writing code | [BigQuery Data Transfer Service](https://docs.cloud.google.com/bigquery/docs/dts-introduction), [Storage Transfer Service](https://docs.cloud.google.com/storage-transfer/docs/overview) |
| Event-driven loads | Start a load when a file arrives | [Cloud Storage triggers](https://docs.cloud.google.com/run/docs/triggering/storage-triggers) |
| Spark | When you already have Spark jobs, or need Spark libraries | [Dataproc](https://docs.cloud.google.com/dataproc/docs/concepts/overview), [Serverless for Apache Spark](https://docs.cloud.google.com/dataproc-serverless/docs/overview) |
| Batch with Beam | The same Apache Beam code for batch and streaming | [Dataflow](https://docs.cloud.google.com/dataflow/docs/overview) |

**Tutorials:** [Stage 3 tutorials](../knowledge/tutorials/gcp/data-engineer/README.md#stage-3-batch-ingestion) teach each topic step by step.

**Practice:** build a pipeline that loads every new Parquet file that arrives in the raw bucket into a partitioned BigQuery table. Then add a column to the source files, and make the pipeline accept it.

**You are done when** a new file appears in BigQuery within minutes, loading the same file twice does not create duplicates, and the new column arrives without a manual change.

## Stage 4: Streaming and change data capture

Ask three questions about every source: how fresh the data must be, how much arrives, and whether rows are changed or deleted later. The answers choose the tool.

| Topic | What to learn | Resource |
|---|---|---|
| Messaging | Receive events from many producers, and deliver each at least once | [Pub/Sub](https://docs.cloud.google.com/pubsub/docs/overview) |
| Message contracts | Schemas that producers and consumers agree on | [Pub/Sub schemas](https://docs.cloud.google.com/pubsub/docs/schemas) |
| Stream processing | Windows, late data, and exactly-once processing with Apache Beam | [Dataflow streaming](https://docs.cloud.google.com/dataflow/docs/concepts/streaming-pipelines), [Beam programming guide](https://beam.apache.org/documentation/programming-guide/) |
| Direct to BigQuery | Write streams straight into tables | [Storage Write API](https://docs.cloud.google.com/bigquery/docs/write-api), [BigQuery subscriptions](https://docs.cloud.google.com/pubsub/docs/bigquery) |
| Change data capture | Copy every insert, update, and delete from a database such as Cloud SQL | [Datastream](https://docs.cloud.google.com/datastream/docs/overview), [BigQuery destination](https://docs.cloud.google.com/datastream/docs/destination-bigquery) |
| The source side | A replication slot keeps WAL on the source until it is read. A stopped stream can fill the disk. | [Configure Cloud SQL for PostgreSQL](https://docs.cloud.google.com/datastream/docs/configure-cloudsql-psql) |

**Practice:** build two pipelines into the warehouse from stage 2. First, stream invented click events through Pub/Sub and Dataflow into BigQuery, counting clicks per page per minute. Second, use Datastream to copy a Cloud SQL PostgreSQL table into BigQuery, then update and delete rows in the source.

**You are done when** both pipelines run, duplicate events are counted once, the updates and deletes appear in BigQuery, and you can say how many seconds behind the source each one is. Stop the pipelines and drop the replication slot afterwards.

## Stage 5: Transformation and orchestration

| Topic | What to learn | Resource |
|---|---|---|
| ELT | Load raw data first, then transform it inside BigQuery with SQL | [ELT in BigQuery](https://docs.cloud.google.com/bigquery/docs/load-transform-export-intro) |
| SQL pipelines | Version-controlled SQL with dependencies, tests, and documentation | [Dataform](https://docs.cloud.google.com/dataform/docs/overview) |
| Incremental tables | Process only new data instead of rebuilding everything | [Incremental tables in Dataform](https://docs.cloud.google.com/dataform/docs/create-tables#configure-incremental-table) |
| Idempotent loads | Use `MERGE` so a job that runs twice gives the same result | [MERGE statement](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/dml-syntax#merge_statement) |
| Slowly changing dimensions | Keep the history of a customer's address, not just the latest value | [Kimball dimensional modeling techniques](https://www.kimballgroup.com/data-warehouse-business-intelligence-resources/kimball-techniques/dimensional-modeling-techniques/) |
| Workflows of many steps | Run jobs in order, retry failures, and backfill old dates with Airflow | [Managed Service for Apache Airflow](https://docs.cloud.google.com/composer/docs/composer-3/composer-overview), formerly Cloud Composer |
| Simple scheduling | Scheduled queries and Workflows, and when they are enough | [Scheduled queries](https://docs.cloud.google.com/bigquery/docs/scheduling-queries), [Workflows](https://docs.cloud.google.com/workflows/docs/overview) |

**Tutorials:** [Stage 5 tutorials](../knowledge/tutorials/gcp/data-engineer/README.md#stage-5-transformation-and-orchestration) teach each topic step by step.

**Practice:** in Dataform, turn the raw CDC table from stage 4 into a cleaned table and a customer dimension that keeps history. Make the fact table incremental. Add tests for unique keys and missing values. Run it twice in a row. Then orchestrate the load from stage 3 and the Dataform run as one Composer DAG.

**You are done when** the second run changes nothing, a broken test stops the pipeline, and you can explain when you would use Composer instead of Dataform's own schedule.

## Stage 6: Data quality and protection

You will build the controls here. Deciding the company-wide rules is part of the [data architect path](gcp-data-architect.md).

| Topic | What to learn | Resource |
|---|---|---|
| Catalog | Register and describe your tables so others can find them | [Dataplex Universal Catalog](https://docs.cloud.google.com/dataplex/docs/catalog-overview) |
| Lineage | See which tables and jobs a report depends on | [Data lineage](https://docs.cloud.google.com/dataplex/docs/about-data-lineage) |
| Quality | Rules that check freshness, nulls, and valid values on a schedule | [Data quality scans](https://docs.cloud.google.com/dataplex/docs/data-quality-overview) |
| Column access | Hide sensitive columns with policy tags, or mask them | [Column-level security](https://docs.cloud.google.com/bigquery/docs/column-level-security-intro), [Data masking](https://docs.cloud.google.com/bigquery/docs/column-data-masking-intro) |
| Row access | Each team sees only its own region's rows | [Row-level security](https://docs.cloud.google.com/bigquery/docs/row-level-security-intro) |
| Finding personal data | Scan for names, emails, and card numbers you did not know you had | [Sensitive Data Protection](https://docs.cloud.google.com/sensitive-data-protection/docs/sensitive-data-protection-overview) |

**Practice:** add a customer email column to the warehouse. Tag it so that analysts see a masked value and one group sees the real value. Add a row access policy by region, and make sure your pipeline's service account still sees every row. Add a quality scan on the orders table, and find the lineage of one report table.

**You are done when** you can log in as an analyst and show the masked email and the filtered rows, the pipeline still runs, and a failed quality rule sends an alert.

## Stage 7: Serving data and machine learning

| Topic | What to learn | Resource |
|---|---|---|
| Dashboards | A semantic layer, so every team calculates "revenue" the same way | [Looker](https://docs.cloud.google.com/looker/docs/intro), [Looker Studio](https://docs.cloud.google.com/looker/docs/studio) |
| Fast dashboards | Cache results in memory for dashboards with many users | [BI Engine](https://docs.cloud.google.com/bigquery/docs/bi-engine-intro) |
| Sharing data | Share datasets with other teams or companies without copying them | [BigQuery sharing](https://docs.cloud.google.com/bigquery/docs/analytics-hub-introduction) |
| Serving applications | When an application needs answers in milliseconds, copy results to a database | [Export to Bigtable](https://docs.cloud.google.com/bigquery/docs/export-to-bigtable) |
| Machine learning in SQL | Train and use models without moving data | [BigQuery ML](https://docs.cloud.google.com/bigquery/docs/bqml-introduction) |
| Vector search | Find similar items using embeddings stored in BigQuery | [Vector search](https://docs.cloud.google.com/bigquery/docs/vector-search-intro) |

**Tutorials:** [Stage 7 tutorials](../knowledge/tutorials/gcp/data-engineer/README.md#stage-7-serving-data-and-machine-learning) teach each topic step by step.

**Practice:** build a dashboard on the curated tables from stage 5. Share one curated dataset with a second project through BigQuery sharing. Train a simple BigQuery ML model that predicts which customers will order again.

**You are done when** the second project can query the shared data without a copy, and the dashboard and the model respect the access rules from stage 6.

## Stage 8: Running pipelines in production

A pipeline that works once is a prototype. A production pipeline tells you when it breaks, can be rerun safely, and costs what you expect.

| Topic | What to learn | Resource |
|---|---|---|
| Pipeline monitoring | Job failures, Dataflow lag, Composer task errors, and data freshness | [Monitor Dataflow](https://docs.cloud.google.com/dataflow/docs/guides/using-monitoring-intf), [Monitor Composer](https://docs.cloud.google.com/composer/docs/composer-3/monitor-environments) |
| Freshness alerts | Alert when a table has not been updated on time | [Alerting](https://docs.cloud.google.com/monitoring/alerts) |
| CI/CD | Test Dataform and Dataflow code on every change, and release through review | [Dataform CI/CD](https://docs.cloud.google.com/dataform/docs/best-practices-repositories), [Cloud Build](https://docs.cloud.google.com/build/docs/overview) |
| Backfills | Reload a past date range without duplicates | [Airflow backfills](https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/dag-run.html#backfill) |
| Cost control | Byte limits, quotas, slot reservations, and storage billing | [Control costs](https://docs.cloud.google.com/bigquery/docs/best-practices-costs), [Workload management](https://docs.cloud.google.com/bigquery/docs/reservations-intro) |
| Recovery | Restore a table with time travel, and rerun from the raw layer | [Time travel](https://docs.cloud.google.com/bigquery/docs/time-travel) |
| Infrastructure | Datasets, buckets, topics, and access from Terraform. The basics are in the [foundations path](gcp-foundations.md#stage-7-infrastructure-as-code). | [Terraform Google provider](https://registry.terraform.io/providers/hashicorp/google/latest/docs) |

**Practice:** add a freshness alert and a failure alert to the pipelines from stages 3 to 5. Put the Dataform repository behind a pull request check. Then delete a day of data from the curated table by mistake, and recover it twice: once with time travel, and once with a backfill from the raw layer.

**You are done when** both alerts fired in a test, a broken SQL change was stopped by the check, and both recoveries gave the same row counts.

## Final project

Build a small data platform for an invented shop, and present it to the team:

- Raw, cleaned, and curated layers, in Cloud Storage and BigQuery
- A daily batch load of supplier files, a stream of click events through Pub/Sub, and CDC from a Cloud SQL orders database
- Transformations in Dataform, incremental where it matters, with tests
- Partitioned and clustered tables, with the bytes scanned by the main reports measured
- Masked personal data, row-level access, a quality scan, and lineage
- A dashboard on the curated layer
- Freshness and failure alerts, and a cost estimate for one month
- Everything created with Terraform, with no keys or passwords in the code

Your mentor then breaks something without warning, such as a source file with a changed schema or a stopped stream. Find it, fix it, backfill the missing data, and write down what happened. Delete everything afterwards.

## Evidence of completion

Keep your work in a Git repository, **without passwords, keys, or account numbers**. Copy this checklist there, and let your mentor tick each item:

- [ ] Stage 1: CSV and Parquet compared, and a lifecycle rule
- [ ] Stage 2: a star schema measured before and after partitioning and clustering
- [ ] Stage 3: an event-driven batch load that handles reruns and new columns
- [ ] Stage 4: a streaming pipeline and a CDC pipeline, with their delay measured
- [ ] Stage 5: tested, incremental Dataform transformations, orchestrated with Composer
- [ ] Stage 6: masked columns, row-level access, a quality rule, and lineage
- [ ] Stage 7: a dashboard, a shared dataset, and a simple model
- [ ] Stage 8: tested alerts, a CI check, and a recovery done two ways
- [ ] Final project: presented, the fault fixed and backfilled, and everything deleted

## Next steps

- Prepare for the [Professional Data Engineer](https://cloud.google.com/learn/certification/data-engineer) certification
- Move on to design decisions in the [data architect path](gcp-data-architect.md)
- Learn the databases your pipelines read from in the [database engineer path](gcp-database-engineer.md)
- Go deeper on a kind of data: [Analytics](postgresql-analytics.md), [Time series](postgresql-time-series.md), or [AI and vector search](postgresql-ai-vector-search.md)
- The same stages exist for [AWS](aws-data-engineer.md) and [Alibaba Cloud](alibaba-cloud-data-engineer.md)
