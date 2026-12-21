---
description: Create a BigQuery Cloud resource connection and a BigLake table over Parquet files in Cloud Storage, so users query the lake without bucket access, with metadata caching and a required partition filter.
owner: Claude
status: draft
level: beginner
topics: [gcp, analytics, security]
last_reviewed:
---

# Create a BigLake table

With a plain external table, every user needs access to the bucket, and anyone with that access can also download the files. A **BigLake table** reads the files through a **connection** with its own service account. Users only need BigQuery permissions, and you can add row and column security as on any table.

> **Status: draft.** Based on the Google Cloud documentation, checked in December 2026. The steps have not yet been run end to end.

## What you will have at the end

- A connection, `lake-conn`, in `europe-west1`, with read access to the clean bucket
- A BigLake table, `lake.trips`, over the clean zone, partitioned by year and month, with metadata caching
- A test that shows a user can query the table with no access to the bucket

Allow about 30 minutes.

## Prerequisites

- [Query files with external tables](query-files-with-external-tables.md)
- The clean Parquet files for January (and February and March, if you did the exercise in [Convert CSV to Parquet](convert-csv-to-parquet.md))

Connections are free. Queries are charged as usual.

## Step 1: Create the connection

```bash
gcloud config configurations activate learn-dev
export DEV_PROJECT=$(gcloud config get-value project)
gcloud services enable bigqueryconnection.googleapis.com

bq mk --connection --location=europe-west1 --project_id=$DEV_PROJECT \
  --connection_type=CLOUD_RESOURCE lake-conn

bq show --connection $DEV_PROJECT.europe-west1.lake-conn
```

The output shows a `serviceAccountId`. Google created that service account for the connection.

## Step 2: Let the connection read the clean bucket

```bash
CONN_SA=$(bq show --format=json --connection $DEV_PROJECT.europe-west1.lake-conn \
  | python3 -c "import json,sys; print(json.load(sys.stdin)['cloudResource']['serviceAccountId'])")
echo $CONN_SA

gcloud storage buckets add-iam-policy-binding gs://$DEV_PROJECT-lake-clean \
  --member=serviceAccount:$CONN_SA --role=roles/storage.objectViewer
```

Only the connection reads the files. People never need this role.

## Step 3: Create the BigLake table

```sql
CREATE EXTERNAL TABLE lake.trips
WITH PARTITION COLUMNS (year INT64, month INT64)
WITH CONNECTION `europe-west1.lake-conn`
OPTIONS (
  format = 'PARQUET',
  uris = ['gs://jdoe-learn-dev-4821-lake-clean/taxi/trips/*'],
  hive_partition_uri_prefix = 'gs://jdoe-learn-dev-4821-lake-clean/taxi/trips',
  require_hive_partition_filter = true,
  max_staleness = INTERVAL 4 HOUR,
  metadata_cache_mode = 'AUTOMATIC'
);
```

Replace the project ID.

- `WITH CONNECTION` makes it a BigLake table.
- `require_hive_partition_filter` refuses queries without a filter on `year` or `month`, which protects against full scans.
- **Metadata caching** keeps the file list and statistics, so BigQuery doesn't list the bucket on every query. `max_staleness` says how old the cache may be; `AUTOMATIC` refreshes it in the background.

## Step 4: Query it

```sql
SELECT COUNT(*) FROM lake.trips;
```

This fails: a partition filter is required.

```sql
SELECT
  DATE(pickup_at) AS day,
  COUNT(*) AS trips,
  ROUND(SUM(total_amount), 2) AS revenue
FROM lake.trips
WHERE year = 2024 AND month = 1
GROUP BY day
ORDER BY day;
```

## Step 5: Query without bucket access

Grant the second account from the foundations path two BigQuery roles, and nothing on the bucket:

```bash
bq add-iam-policy-binding --member=user:tester@gmail.com \
  --role=roles/bigquery.dataViewer $DEV_PROJECT:lake.trips
gcloud projects add-iam-policy-binding $DEV_PROJECT \
  --member=user:tester@gmail.com --role=roles/bigquery.jobUser
```

Signed in as the tester, run the query from step 4 in the console: it works. Then try to list the bucket with `gcloud storage ls gs://$DEV_PROJECT-lake-clean`: access is denied. Remove both roles afterwards.

## Step 6: Know what BigLake adds

| | External table | BigLake table |
|---|---|---|
| Users need bucket access | Yes | No |
| Row-level and column-level security | No | Yes |
| Metadata caching | No | Yes |
| Reads from other engines, such as Spark, with the same security | No | Yes, through the BigLake connectors |

## What you learned

- A connection is a service account that BigQuery uses to read files.
- BigLake tables let users query files without bucket access.
- Metadata caching and required partition filters make lake queries faster and safer.

## Exercise

Add a row access policy to `lake.trips` that lets the tester see only trips with `payment_type = 1`. Use `CREATE ROW ACCESS POLICY`, and check the result as the tester.

## Next steps

- Next tutorial: [Create an Iceberg table](create-an-iceberg-table.md)
- All tutorials for this stage: [Stage 1: Storage and the data lake](README.md#stage-1-storage-and-the-data-lake)
- Learning path: [Google Cloud for data engineers](../../../../learning-paths/gcp-data-engineer.md#stage-1-storage-and-the-data-lake), stage 1

## Sources

- [Introduction to BigLake tables](https://docs.cloud.google.com/bigquery/docs/biglake-intro)
- [Create a Cloud resource connection](https://docs.cloud.google.com/bigquery/docs/create-cloud-resource-connection)
- [Create BigLake tables for Cloud Storage](https://docs.cloud.google.com/bigquery/docs/create-cloud-storage-table-biglake)
- [Metadata caching for external tables](https://docs.cloud.google.com/bigquery/docs/metadata-caching-external-tables)
