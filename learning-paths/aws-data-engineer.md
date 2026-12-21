---
description: A role path for building and running data pipelines on AWS, from S3 and Redshift to streaming, transformation, quality, and operations.
owner: Claude
status: draft
level: intermediate
topics: [aws, analytics]
last_reviewed:
---

# AWS for data engineers learning path

This path teaches you to build data pipelines on AWS. You will store data in S3 and Redshift, bring it in by batch, streaming, and change data capture (CDC), transform and test it, protect it, and keep the pipelines running.

It is a role path in the AWS series. It builds on [AWS foundations](aws-foundations.md), and doesn't repeat it. The [data architect path](aws-data-architect.md) continues where this one ends.

## Who this is for

Data engineers, analytics engineers, and database engineers who build pipelines and warehouses, and who are new to AWS's data services.

## Prerequisites

- The [AWS foundations learning path](aws-foundations.md), or equal experience with accounts, IAM, networks, CloudWatch, and Terraform
- Good SQL, and the ideas in stage 2 of the [Analytics learning path](postgresql-analytics.md): fact and dimension tables, and why reports need a different design
- Basic Python, enough to read and change a short pipeline
- Git, for pipelines that are reviewed and versioned
- An AWS account for testing
- A mentor who reviews your work at the end of each stage

## What you will be able to do

- Store data in the right format and place, in S3 or in Redshift
- Design Redshift tables and S3 layouts that are fast and cheap to query
- Build batch, streaming, and CDC pipelines, and choose between them
- Transform data with tested, version-controlled SQL, and orchestrate the steps
- Check data quality, and protect sensitive columns and rows
- Monitor pipelines, control their cost, and recover from failures

## The stages

| Stage | Focus | Level |
|---|---|---|
| [1](#stage-1-storage-and-the-data-lake) | Storage and the data lake | Beginner |
| [2](#stage-2-redshift-as-the-warehouse) | Redshift as the warehouse | Intermediate |
| [3](#stage-3-batch-ingestion) | Batch ingestion | Intermediate |
| [4](#stage-4-streaming-and-change-data-capture) | Streaming and change data capture | Advanced |
| [5](#stage-5-transformation-and-orchestration) | Transformation and orchestration | Intermediate |
| [6](#stage-6-data-quality-and-protection) | Data quality and protection | Advanced |
| [7](#stage-7-serving-data-and-machine-learning) | Serving data and machine learning | Intermediate |
| [8](#stage-8-running-pipelines-in-production) | Running pipelines in production | Advanced |

> **Cloud resources cost money while they exist, even when nobody uses them.** Use a test account, set a budget alert first, and delete everything at the end of each practice. Kinesis streams, MSK clusters, MWAA environments, and DMS instances cost money every hour. Athena charges for the data each query scans: set a [data usage limit](https://docs.aws.amazon.com/athena/latest/ug/workgroups-setting-control-limits-cloudwatch.html) on your workgroup before you start stage 1.

## Stage 1: Storage and the data lake

| Topic | What to learn | Resource |
|---|---|---|
| Buckets for data | Prefixes, storage classes, and lifecycle rules for raw data. The basics are in the [foundations path](aws-foundations.md#stage-4-compute-and-storage-basics). | [S3 storage classes](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-class-intro.html) |
| File formats | Why Parquet beats CSV and JSON for analytics, and how partitioned folders help | [Athena performance tuning](https://docs.aws.amazon.com/athena/latest/ug/performance-tuning.html) |
| Catalog | Tables over files, found by crawlers or defined by hand | [AWS Glue Data Catalog](https://docs.aws.amazon.com/glue/latest/dg/catalog-and-crawler.html) |
| Open table formats | Apache Iceberg adds tables, schema changes, and time travel to files in S3 | [Apache Iceberg](https://iceberg.apache.org/docs/latest/), [S3 Tables](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-tables.html) |
| Query in place | Run SQL on files in S3 without loading them | [Amazon Athena](https://docs.aws.amazon.com/athena/latest/ug/what-is.html) |
| Lake layers | Raw, cleaned, and curated zones (often called bronze, silver, and gold) | [What is a data lake?](https://aws.amazon.com/what-is/data-lake/) |

**Practice:** load the same public dataset into S3 as CSV and as Parquet, partitioned by date. Register both in the Glue Data Catalog, query them with Athena, and compare the data scanned. Add a lifecycle rule to the raw zone.

**You are done when** you can explain the difference in data scanned, and say which data you would keep as files and which you would load into Redshift.

## Stage 2: Redshift as the warehouse

Redshift charges for compute (by node or by Redshift Processing Unit) and storage. Good table design keeps both low, and it also makes queries faster.

| Topic | What to learn | Resource |
|---|---|---|
| Architecture | Leader and compute nodes, managed storage, and columnar blocks | [Redshift architecture](https://docs.aws.amazon.com/redshift/latest/dg/c_high_level_system_architecture.html) |
| Serverless or provisioned | Pay for use, or for reserved nodes | [Redshift Serverless](https://docs.aws.amazon.com/redshift/latest/mgmt/serverless-whatis.html) |
| Distribution | How rows are spread across nodes, and why joins move data | [Distribution styles](https://docs.aws.amazon.com/redshift/latest/dg/c_choosing_dist_sort.html) |
| Sort keys | Skip blocks that can't match a filter | [Sort keys](https://docs.aws.amazon.com/redshift/latest/dg/t_Sorting_data.html) |
| Lake queries | Query S3 tables from Redshift | [Redshift Spectrum](https://docs.aws.amazon.com/redshift/latest/dg/c-using-spectrum.html) |
| Precomputed results | Materialized views, and automatic refresh | [Materialized views](https://docs.aws.amazon.com/redshift/latest/dg/materialized-view-overview.html) |
| Query cost | Find expensive queries in the system views | [Monitoring queries](https://docs.aws.amazon.com/redshift/latest/dg/c-monitoring-queries.html) |

**Practice:** design a star schema for online sales, with an orders fact table and customer, product, and date dimensions. Build it twice in Redshift Serverless: once with automatic settings, and once with a sort key on order date and the right distribution for the largest join. Run the same five report queries on both.

**You are done when** you can show the time and the compute used for each query on both designs, and explain the difference.

## Stage 3: Batch ingestion

Most data still arrives in batches. Batch pipelines are cheap and easy to rerun, so start here.

| Topic | What to learn | Resource |
|---|---|---|
| Bulk loads | Load files from S3 into Redshift with `COPY` | [COPY](https://docs.aws.amazon.com/redshift/latest/dg/r_COPY.html), [Auto-copy from S3](https://docs.aws.amazon.com/redshift/latest/dg/loading-data-copy-job.html) |
| ETL jobs | Spark jobs without a cluster, and how they handle schema changes | [AWS Glue ETL](https://docs.aws.amazon.com/glue/latest/dg/author-job-glue.html) |
| SaaS sources | Copy data from SaaS applications without writing code | [Amazon AppFlow](https://docs.aws.amazon.com/appflow/latest/userguide/what-is-appflow.html) |
| File transfers | Move files from on-premises or partners | [AWS DataSync](https://docs.aws.amazon.com/datasync/latest/userguide/what-is-datasync.html), [Transfer Family](https://docs.aws.amazon.com/transfer/latest/userguide/what-is-aws-transfer-family.html) |
| Event-driven loads | Start a job when a file arrives | [S3 event notifications](https://docs.aws.amazon.com/AmazonS3/latest/userguide/EventNotifications.html) |
| Spark at scale | When you already have Spark jobs, or need full control | [Amazon EMR Serverless](https://docs.aws.amazon.com/emr/latest/EMR-Serverless-UserGuide/emr-serverless.html) |

**Practice:** build a pipeline that loads every new Parquet file that arrives in the raw bucket into a Redshift table. Then add a column to the source files, and make the pipeline accept it.

**You are done when** a new file appears in Redshift within minutes, loading the same file twice does not create duplicates, and the new column arrives without a manual change.

## Stage 4: Streaming and change data capture

Ask three questions about every source: how fresh the data must be, how much arrives, and whether rows are changed or deleted later. The answers choose the tool.

| Topic | What to learn | Resource |
|---|---|---|
| Streams | Shards, ordering, retention, and at-least-once delivery | [Kinesis Data Streams](https://docs.aws.amazon.com/streams/latest/dev/introduction.html) |
| Kafka | Managed Apache Kafka, when teams already use Kafka | [Amazon MSK](https://docs.aws.amazon.com/msk/latest/developerguide/what-is-msk.html) |
| Message contracts | Schemas that producers and consumers agree on | [Glue Schema Registry](https://docs.aws.amazon.com/glue/latest/dg/schema-registry.html) |
| Stream processing | Windows, late data, and exactly-once processing with Apache Flink | [Managed Service for Apache Flink](https://docs.aws.amazon.com/managed-flink/latest/java/what-is.html) |
| Delivery | Deliver streams to S3, Redshift, or Iceberg tables without code | [Amazon Data Firehose](https://docs.aws.amazon.com/firehose/latest/dev/what-is-this-service.html) |
| Change data capture | Copy every insert, update, and delete from a database | [DMS ongoing replication](https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Task.CDC.html), [Zero-ETL to Redshift](https://docs.aws.amazon.com/redshift/latest/mgmt/zero-etl-using.html) |
| The source side | A replication slot keeps WAL on the source until it is read. A stopped task can fill the disk. | [PostgreSQL as a DMS source](https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Source.PostgreSQL.html) |

**Practice:** build two pipelines into the warehouse from stage 2. First, stream invented click events through Kinesis and Managed Flink, counting clicks per page per minute, and deliver the result with Firehose. Second, copy an RDS PostgreSQL table into Redshift with a zero-ETL integration or DMS, then update and delete rows in the source.

**You are done when** both pipelines run, duplicate events are counted once, the updates and deletes appear in Redshift, and you can say how many seconds behind the source each one is. Stop the pipelines and check that no replication slot is left behind.

## Stage 5: Transformation and orchestration

| Topic | What to learn | Resource |
|---|---|---|
| ELT | Load raw data first, then transform it inside Redshift with SQL | [Redshift best practices for loading](https://docs.aws.amazon.com/redshift/latest/dg/c_loading-data-best-practices.html) |
| SQL pipelines | Version-controlled SQL with dependencies, tests, and documentation | [dbt with Redshift](https://docs.getdbt.com/docs/core/connect-data-platform/redshift-setup) |
| Incremental models | Process only new data instead of rebuilding everything | [dbt incremental models](https://docs.getdbt.com/docs/build/incremental-models) |
| Idempotent loads | Use `MERGE` so a job that runs twice gives the same result | [MERGE in Redshift](https://docs.aws.amazon.com/redshift/latest/dg/r_MERGE.html) |
| Slowly changing dimensions | Keep the history of a customer's address, not just the latest value | [Kimball dimensional modeling techniques](https://www.kimballgroup.com/data-warehouse-business-intelligence-resources/kimball-techniques/dimensional-modeling-techniques/) |
| Workflows of many steps | Run jobs in order, retry failures, and backfill old dates with Airflow | [Amazon MWAA](https://docs.aws.amazon.com/mwaa/latest/userguide/what-is-mwaa.html) |
| Simple orchestration | State machines, and when they are enough | [AWS Step Functions](https://docs.aws.amazon.com/step-functions/latest/dg/welcome.html) |

**Practice:** with dbt, turn the raw CDC table from stage 4 into a cleaned table and a customer dimension that keeps history. Make the fact table incremental. Add tests for unique keys and missing values. Run it twice in a row. Then orchestrate the load from stage 3 and the dbt run as one MWAA DAG.

**You are done when** the second run changes nothing, a broken test stops the pipeline, and you can explain when you would use Step Functions instead of MWAA.

## Stage 6: Data quality and protection

You will build the controls here. Deciding the company-wide rules is part of the [data architect path](aws-data-architect.md).

| Topic | What to learn | Resource |
|---|---|---|
| Catalog and lineage | Publish tables so others can find them, and see where data comes from | [Amazon SageMaker Catalog](https://docs.aws.amazon.com/sagemaker-unified-studio/latest/userguide/working-with-business-catalog.html), [Data lineage](https://docs.aws.amazon.com/sagemaker-unified-studio/latest/userguide/datazone-data-lineage.html) |
| Quality | Rules that check freshness, nulls, and valid values | [AWS Glue Data Quality](https://docs.aws.amazon.com/glue/latest/dg/glue-data-quality.html) |
| Lake permissions | Table, column, and row access to the lake, granted centrally | [AWS Lake Formation](https://docs.aws.amazon.com/lake-formation/latest/dg/what-is-lake-formation.html), [Data filters](https://docs.aws.amazon.com/lake-formation/latest/dg/data-filtering.html) |
| Warehouse rows | Each team sees only its own region's rows | [Row-level security in Redshift](https://docs.aws.amazon.com/redshift/latest/dg/t_rls.html) |
| Warehouse columns | Mask sensitive columns for some users | [Dynamic data masking](https://docs.aws.amazon.com/redshift/latest/dg/t_ddm.html) |
| Finding personal data | Scan S3 for names, emails, and card numbers you did not know you had | [Amazon Macie](https://docs.aws.amazon.com/macie/latest/user/what-is-macie.html) |

**Practice:** add a customer email column to the warehouse. Mask it so that analysts see a partial value and one group sees the real value. Add a row-level security policy by region, and make sure your pipeline's role still sees every row. Add a Glue Data Quality ruleset on the orders data in S3, and grant one table in the lake through Lake Formation.

**You are done when** you can log in as an analyst and show the masked email and the filtered rows, the pipeline still runs, and a failed quality rule sends an alert.

## Stage 7: Serving data and machine learning

| Topic | What to learn | Resource |
|---|---|---|
| Dashboards | Datasets, a shared definition of measures, and fast in-memory queries | [Amazon QuickSight](https://docs.aws.amazon.com/quicksight/latest/user/welcome.html) |
| Sharing data | Share live Redshift data with other teams or accounts without copying it | [Redshift data sharing](https://docs.aws.amazon.com/redshift/latest/dg/datashare-overview.html) |
| Sharing outside | Publish or subscribe to data from other companies | [AWS Data Exchange](https://docs.aws.amazon.com/data-exchange/latest/userguide/what-is.html) |
| Serving applications | When an application needs answers in milliseconds, copy results to a database | [DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html) |
| Machine learning in SQL | Train and use models from Redshift | [Redshift ML](https://docs.aws.amazon.com/redshift/latest/dg/machine_learning.html) |
| Platform for ML | Where SageMaker fits, and where the data engineer's job ends | [Amazon SageMaker Unified Studio](https://docs.aws.amazon.com/sagemaker-unified-studio/latest/userguide/what-is-sagemaker-unified-studio.html) |

**Practice:** build a dashboard on the curated tables from stage 5. Share one curated schema with a second Redshift workgroup through data sharing. Train a simple Redshift ML model that predicts which customers will order again.

**You are done when** the second workgroup can query the shared data without a copy, and the dashboard and the model respect the access rules from stage 6.

## Stage 8: Running pipelines in production

A pipeline that works once is a prototype. A production pipeline tells you when it breaks, can be rerun safely, and costs what you expect.

| Topic | What to learn | Resource |
|---|---|---|
| Pipeline monitoring | Job failures, stream lag, and DAG task errors | [Monitoring Glue](https://docs.aws.amazon.com/glue/latest/dg/monitor-glue.html), [Monitoring MWAA](https://docs.aws.amazon.com/mwaa/latest/userguide/cw-metrics.html) |
| Freshness alerts | Alert when a table has not been updated on time | [CloudWatch alarms](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html) |
| CI/CD | Test dbt and Glue code on every change, and release through review | [dbt CI jobs](https://docs.getdbt.com/docs/deploy/continuous-integration), [CodeBuild](https://docs.aws.amazon.com/codebuild/latest/userguide/welcome.html) |
| Backfills | Reload a past date range without duplicates | [Airflow backfills](https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/dag-run.html#backfill) |
| Cost control | Athena workgroup limits, Redshift Serverless limits, and usage limits | [Redshift Serverless usage limits](https://docs.aws.amazon.com/redshift/latest/mgmt/serverless-workgroup-max-rpu.html), [Athena workgroups](https://docs.aws.amazon.com/athena/latest/ug/workgroups-manage-queries-control-costs.html) |
| Recovery | Restore a table from a snapshot, and rerun from the raw layer | [Redshift snapshots](https://docs.aws.amazon.com/redshift/latest/mgmt/working-with-snapshots.html), [S3 Versioning](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Versioning.html) |
| Infrastructure | Buckets, catalogs, streams, and access from Terraform. The basics are in the [foundations path](aws-foundations.md#stage-7-infrastructure-as-code). | [AWS provider](https://registry.terraform.io/providers/hashicorp/aws/latest/docs) |

**Practice:** add a freshness alarm and a failure alarm to the pipelines from stages 3 to 5. Put the dbt project behind a pull request check. Then delete a day of data from the curated table by mistake, and recover it twice: once from a snapshot, and once with a backfill from the raw layer.

**You are done when** both alarms fired in a test, a broken SQL change was stopped by the check, and both recoveries gave the same row counts.

## Final project

Build a small data platform for an invented shop, and present it to the team:

- Raw, cleaned, and curated layers, in S3 and Redshift
- A daily batch load of supplier files, a stream of click events through Kinesis, and CDC from an RDS orders database
- Transformations in dbt, incremental where it matters, with tests
- Tables with sort and distribution choices, with the cost of the main reports measured
- Masked personal data, row-level access, a quality ruleset, and Lake Formation permissions
- A dashboard on the curated layer
- Freshness and failure alarms, and a cost estimate for one month
- Everything created with Terraform, with no keys or passwords in the code

Your mentor then breaks something without warning, such as a source file with a changed schema or a stopped stream. Find it, fix it, backfill the missing data, and write down what happened. Delete everything afterwards.

## Evidence of completion

Keep your work in a Git repository, **without passwords, keys, or account numbers**. Copy this checklist there, and let your mentor tick each item:

- [ ] Stage 1: CSV and Parquet compared in Athena, and a lifecycle rule
- [ ] Stage 2: a star schema measured with two table designs
- [ ] Stage 3: an event-driven batch load that handles reruns and new columns
- [ ] Stage 4: a streaming pipeline and a CDC pipeline, with their delay measured
- [ ] Stage 5: tested, incremental dbt models, orchestrated with MWAA
- [ ] Stage 6: masked columns, row-level access, a quality ruleset, and lake permissions
- [ ] Stage 7: a dashboard, a data share, and a simple model
- [ ] Stage 8: tested alarms, a CI check, and a recovery done two ways
- [ ] Final project: presented, the fault fixed and backfilled, and everything deleted

## Next steps

- Prepare for the [AWS Certified Data Engineer – Associate](https://aws.amazon.com/certification/certified-data-engineer-associate/) certification
- Move on to design decisions in the [data architect path](aws-data-architect.md)
- Learn the databases your pipelines read from in the [database engineer path](aws-database-engineer.md)
- The same stages exist for [Google Cloud](gcp-data-engineer.md) and [Alibaba Cloud](alibaba-cloud-data-engineer.md)
