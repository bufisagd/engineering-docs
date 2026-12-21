# Google Cloud for data engineers: tutorials

These tutorials belong to the [Google Cloud for data engineers learning path](../../../../learning-paths/gcp-data-engineer.md), and are grouped by its stages. Tutorials in a stage build on each other. Do them in order, unless the stage says otherwise. When you finish a stage, do its practice task in the learning path, and show the result to your mentor.

The [conventions](../README.md#conventions) apply to all Google Cloud tutorials.

## Stage 1: Storage and the data lake

Level: beginner.

The tutorials use the public **New York City taxi trip** data, published as monthly Parquet files by the NYC Taxi and Limousine Commission.

**Before you start:**

- The [Google Cloud foundations tutorials](../foundations/README.md), or equal experience. You need the dev project and `gcloud`; the `bq` tool comes with it.
- Python 3, for one tutorial. Cloud Shell has it.
- About 2 GB of free disk space for the downloaded and converted files

| Order | Tutorial | Topic in the path | Time | You will |
|---|---|---|---|---|
| 1 | [Organize a data lake bucket](organize-a-data-lake-bucket.md) | Buckets for data, Lake layers | 30 min | Create raw, clean, and curated buckets, upload taxi data, and add lifecycle rules |
| 2 | [Convert CSV to Parquet](convert-csv-to-parquet.md) | File formats | 30 min | Convert a CSV file to Parquet with DuckDB, and compare size and speed |
| 3 | [Query files with external tables](query-files-with-external-tables.md) | External data, File formats | 30 min | Query CSV and Parquet files from BigQuery, and compare the bytes scanned |
| 4 | [Create a BigLake table](create-a-biglake-table.md) | External data | 30 min | Query files through a connection, so users need no bucket access |
| 5 | [Create an Iceberg table](create-an-iceberg-table.md) | Open table formats | 30 min | Write an Apache Iceberg table to the curated bucket from BigQuery |

**When you finish:**

- Keep the buckets, the `lake` dataset, and the connection `lake-conn`. Stages 2 and 3 use them.
- Delete the local files you downloaded, if you need the disk space.

## Stage 2: BigQuery as the warehouse

Level: intermediate.

The tutorials use `bigquery-public-data.thelook_ecommerce`, a public dataset of a made-up online clothing shop with orders, order items, users, and products. It is stored in the `US` multi-region, so the datasets in this stage are in `US` too: BigQuery can't join tables in different locations.

**Before you start:**

- The [stage 1 tutorials](#stage-1-storage-and-the-data-lake), or equal experience with BigQuery and `bq`
- Good SQL, including joins and `GROUP BY`

| Order | Tutorial | Topic in the path | Time | You will |
|---|---|---|---|---|
| 1 | [Create datasets](create-datasets.md) | Architecture, Datasets | 30 min | Create datasets with locations, expiration, and access, and copy the shop data |
| 2 | [Estimate query cost](estimate-query-cost.md) | Pricing, Query cost | 25 min | Estimate bytes with a dry run, cap a query's cost, and compare pricing models |
| 3 | [Partition a table](partition-a-table.md) | Partitioning | 30 min | Build a sales fact table partitioned by date, and measure the bytes it saves |
| 4 | [Cluster a table](cluster-a-table.md) | Clustering | 25 min | Cluster the fact table by customer, and measure again |
| 5 | [Use nested and repeated fields](use-nested-and-repeated-fields.md) | Nested data | 30 min | Store order items inside orders, and query them with `UNNEST` |
| 6 | [Create a materialized view](create-a-materialized-view.md) | Precomputed results | 25 min | Precompute daily revenue, and see BigQuery use it automatically |
| 7 | [Find expensive queries](find-expensive-queries.md) | Query cost | 25 min | Rank queries and users by bytes and slot time from the jobs history |

**When you finish:**

- Keep the `shop` dataset. Stage 5 transforms it with Dataform.

## Stage 3: Batch ingestion

Level: intermediate.

They load the taxi trip files from the stage 1 data lake into BigQuery tables in a new dataset, `taxi`, in `europe-west1`.

**Before you start:**

- The [stage 1 tutorials](#stage-1-storage-and-the-data-lake), with the lake buckets and the clean Parquet files for January to March
- The [stage 2 tutorials](#stage-2-bigquery-as-the-warehouse), for partitioning and clustering
- The network `learn-vpc` from the foundations path, for the Spark and Dataflow tutorials

| Order | Tutorial | Topic in the path | Time | You will |
|---|---|---|---|---|
| 1 | [Load files into BigQuery](load-files-into-bigquery.md) | Load jobs | 30 min | Load Parquet files into a partitioned table, and reload a month without duplicates |
| 2 | [Handle schema changes](handle-schema-changes.md) | Schema changes | 25 min | Accept a new column from the source, and know which changes need a new table |
| 3 | [Schedule a data transfer](schedule-a-data-transfer.md) | SaaS and other clouds | 25 min | Load files on a schedule with the Data Transfer Service, and copy buckets with Storage Transfer Service |
| 4 | [Load files when they arrive](load-files-when-they-arrive.md) | Event-driven loads | 40 min | Deploy a function that loads each new file into BigQuery |
| 5 | [Run a Spark job without a cluster](run-a-spark-job-serverless.md) | Spark | 35 min | Run PySpark on Serverless for Apache Spark, reading the lake and writing to BigQuery |
| 6 | [Run a batch Dataflow pipeline](run-a-batch-dataflow-pipeline.md) | Batch with Beam | 40 min | Write an Apache Beam pipeline and run it on Dataflow |

**When you finish:**

- Keep the `taxi` dataset and the function from tutorial 4. Stage 5 transforms the tables.

## Stage 5: Transformation and orchestration

Level: intermediate.

**Before you start:**

- The [stage 3 tutorials](#stage-3-batch-ingestion), with `taxi.trips`, `taxi.zones_beam`, and the function `load-trips`
- The `shop` dataset from [stage 2](#stage-2-bigquery-as-the-warehouse)
- The path's stage 4, streaming and change data capture, has no tutorials yet. These tutorials use the batch tables from stage 3 instead of a change data capture (CDC) table.

| Order | Tutorial | Topic in the path | Time | You will |
|---|---|---|---|---|
| 1 | [Transform with SQL in BigQuery](transform-with-sql-in-bigquery.md) | ELT | 30 min | Build cleaned and summary tables from loaded data, inside BigQuery |
| 2 | [Build a Dataform pipeline](build-a-dataform-pipeline.md) | SQL pipelines | 45 min | Turn the SQL into a Dataform repository with dependencies and tests |
| 3 | [Make a Dataform table incremental](make-a-dataform-table-incremental.md) | Incremental tables | 30 min | Process only new months, and check that a second run changes nothing |
| 4 | [Merge changes into a table](merge-changes-into-a-table.md) | Idempotent loads | 25 min | Apply inserts, updates, and deletes with one `MERGE` that is safe to rerun |
| 5 | [Keep history with SCD type 2](keep-history-with-scd-type-2.md) | Slowly changing dimensions | 35 min | Build a customer dimension that keeps every old address |
| 6 | [Schedule queries and workflows](schedule-queries-and-workflows.md) | Simple scheduling | 45 min | Run SQL on a schedule, schedule the Dataform pipeline, and chain steps with Workflows |
| 7 | [Orchestrate with Airflow](orchestrate-with-airflow.md) | Workflows of many steps | 90 min | Run the load and the Dataform pipeline as one Airflow DAG, then delete the environment |

**When you finish:**

- Delete the Airflow environment if you haven't; it costs money every hour.
- Keep the curated tables. Stage 7 builds dashboards and models on them.

## Stage 7: Serving data and machine learning

Level: intermediate. Tutorials 1 and 2 build on each other. The others can be done in any order.

**Before you start:**

- The [stage 5 tutorials](#stage-5-transformation-and-orchestration), with `taxi_curated.daily_zone_revenue` in `europe-west1`
- The `shop` dataset from [stage 2](#stage-2-bigquery-as-the-warehouse), in `US`
- Your second project, `jdoe-learn-prod-4821`, from the [foundations path](../foundations/README.md#stage-1-projects-and-cost)
- The path's stage 6, data governance and security, has no tutorials yet. Where it matters, the tutorials point out how access rules apply.

| Order | Tutorial | Topic in the path | Time | You will |
|---|---|---|---|---|
| 1 | [Build a Looker Studio dashboard](build-a-looker-studio-dashboard.md) | Dashboards | 40 min | Chart the curated taxi tables, and choose whose access rules the dashboard uses |
| 2 | [Speed up dashboards with BI Engine](speed-up-dashboards-with-bi-engine.md) | Fast dashboards | 25 min | Reserve memory for the dashboard's tables and see queries served from it |
| 3 | [Share a dataset with BigQuery sharing](share-a-dataset-with-bigquery-sharing.md) | Sharing data | 35 min | Publish a curated dataset and query it from another project without a copy |
| 4 | [Serve results to an application](serve-results-to-an-application.md) | Serving applications | 45 min | Export a summary to Bigtable and read one row in milliseconds |
| 5 | [Train a model with BigQuery ML](train-a-model-with-bigquery-ml.md) | Machine learning in SQL | 45 min | Predict which customers will order again, and judge the model |
| 6 | [Search by meaning with vector search](search-by-meaning-with-vector-search.md) | Vector search | 40 min | Turn product names into embeddings and find similar products |

Tutorials 2 and 4 use paid capacity that bills by the hour. Each one tells you how to remove it at the end.

**When you finish:**

- Check that you removed the BI Engine reservation, the BigQuery reservation, and the Bigtable instance.
