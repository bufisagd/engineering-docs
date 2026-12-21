# Google Cloud for data engineers, stage 3: Batch ingestion

These tutorials teach the topics of [stage 3 of the Google Cloud for data engineers learning path](../../../../../learning-paths/gcp-data-engineer.md#stage-3-batch-ingestion), one topic at a time. Do them in order: each one uses what the one before it created.

They load the taxi trip files from the stage 1 data lake into BigQuery tables in a new dataset, `taxi`, in `europe-west1`.

## Before you start

- The [stage 1 tutorials](../stage-1/README.md), with the lake buckets and the clean Parquet files for January to March
- The [stage 2 tutorials](../stage-2/README.md), for partitioning and clustering
- The network `learn-vpc` from the foundations path, for the Spark and Dataflow tutorials

## Tutorials

| Order | Tutorial | Topic in the path | Time | You will |
|---|---|---|---|---|
| 1 | [Load files into BigQuery](load-files-into-bigquery.md) | Load jobs | 30 min | Load Parquet files into a partitioned table, and reload a month without duplicates |
| 2 | [Handle schema changes](handle-schema-changes.md) | Schema changes | 25 min | Accept a new column from the source, and know which changes need a new table |
| 3 | [Schedule a data transfer](schedule-a-data-transfer.md) | SaaS and other clouds | 25 min | Load files on a schedule with the Data Transfer Service, and copy buckets with Storage Transfer Service |
| 4 | [Load files when they arrive](load-files-when-they-arrive.md) | Event-driven loads | 40 min | Deploy a function that loads each new file into BigQuery |
| 5 | [Run a Spark job without a cluster](run-a-spark-job-serverless.md) | Spark | 35 min | Run PySpark on Serverless for Apache Spark, reading the lake and writing to BigQuery |
| 6 | [Run a batch Dataflow pipeline](run-a-batch-dataflow-pipeline.md) | Batch with Beam | 40 min | Write an Apache Beam pipeline and run it on Dataflow |

## When you finish

- Keep the `taxi` dataset and the function from tutorial 4. Stage 5 transforms the tables.
- Do the stage's practice task in the learning path, and show the result to your mentor.

## Related

- [All Google Cloud tutorials](../../README.md)
