---
description: Create a BigQuery dataset and external tables over CSV and Parquet files in Cloud Storage, and compare the bytes each query scans with INFORMATION_SCHEMA.JOBS_BY_USER.
owner: Claude
status: draft
level: beginner
topics: [gcp, analytics]
last_reviewed:
---

# Query files with external tables

You don't have to load files into BigQuery to query them. An **external table** points at files in Cloud Storage, and BigQuery reads them at query time. In this tutorial you query the same data as CSV and as Parquet, and see why the format matters for cost.

> **Status: draft.** Based on the Google Cloud documentation, checked in December 2026. The steps have not yet been run end to end.

## What you will have at the end

- A dataset, `lake`, in `europe-west1`
- Two external tables over the same January trips: `trips_csv` and `trips_parquet`
- A partitioned external table over all three months
- The bytes scanned by the same query on each, from the jobs history

Allow about 30 minutes.

## Prerequisites

- [Convert CSV to Parquet](convert-csv-to-parquet.md)

BigQuery's on-demand pricing includes 1 TiB of queries a month for free. This tutorial scans about 2 GB.

## Step 1: Create a dataset

A **dataset** holds tables and views, in one location. It must be in a location that can read your bucket; same region is simplest.

```bash
gcloud config configurations activate learn-dev
export DEV_PROJECT=$(gcloud config get-value project)
gcloud services enable bigquery.googleapis.com

bq --location=europe-west1 mk --dataset \
  --description="Tables over the data lake" \
  $DEV_PROJECT:lake
```

## Step 2: Create the external tables

Open **BigQuery** in the console, or use `bq query --use_legacy_sql=false`. Replace the project ID in the bucket names:

```sql
CREATE EXTERNAL TABLE lake.trips_csv
OPTIONS (
  format = 'CSV',
  uris = ['gs://jdoe-learn-dev-4821-lake-raw/taxi/yellow_csv/year=2024/month=01/*.csv'],
  skip_leading_rows = 1
);

CREATE EXTERNAL TABLE lake.trips_parquet
OPTIONS (
  format = 'PARQUET',
  uris = ['gs://jdoe-learn-dev-4821-lake-raw/taxi/yellow/year=2024/month=01/*.parquet']
);
```

With no column list, BigQuery detects the schema from the files. Look at both in the console: the CSV columns may have guessed types, the Parquet ones have the types stored in the file.

## Step 3: Run the same query on both

```sql
SELECT ROUND(AVG(trip_distance), 3) AS avg_distance FROM lake.trips_csv;
SELECT ROUND(AVG(trip_distance), 3) AS avg_distance FROM lake.trips_parquet;
```

Both give the same answer. In the console, the **Job information** tab shows **Bytes processed** for each.

## Step 4: Compare the bytes in the jobs history

```sql
SELECT
  creation_time,
  REGEXP_EXTRACT(query, r'FROM (\S+)') AS source,
  ROUND(total_bytes_processed / POW(1024, 2), 1) AS mb_processed,
  TIMESTAMP_DIFF(end_time, start_time, MILLISECOND) AS ms
FROM `region-europe-west1`.INFORMATION_SCHEMA.JOBS_BY_USER
WHERE creation_time > TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 1 HOUR)
  AND statement_type = 'SELECT'
ORDER BY creation_time DESC
LIMIT 5;
```

The CSV query processed the whole file, hundreds of MB. The Parquet query processed only the `trip_distance` column, a few MB. With on-demand pricing, you pay per byte processed, so the Parquet query costs a small fraction.

Note that a **dry run** (`bq query --dry_run`) can't estimate bytes for most external tables; it does for native BigQuery tables, as you see in stage 2.

## Step 5: Query all months with partitions

Point one table at all the months, and let BigQuery read `year` and `month` from the folder names:

```sql
CREATE EXTERNAL TABLE lake.trips_raw
WITH PARTITION COLUMNS
OPTIONS (
  format = 'PARQUET',
  uris = ['gs://jdoe-learn-dev-4821-lake-raw/taxi/yellow/*'],
  hive_partition_uri_prefix = 'gs://jdoe-learn-dev-4821-lake-raw/taxi/yellow'
);

SELECT month, COUNT(*) AS trips FROM lake.trips_raw GROUP BY month ORDER BY month;
SELECT COUNT(*) FROM lake.trips_raw WHERE month = 2;
```

`WITH PARTITION COLUMNS` and no list means "detect them". The second query reads only the February folder: compare its bytes with a query over all months.

## Step 6: Know the limits

External tables are good for exploring files and for data you rarely query. Compared with native tables, they are slower, can't be partitioned beyond folder names, and each user needs read access to the bucket. The next tutorial fixes the last point.

## What you learned

- An external table queries files in place, with the schema from the files or your list.
- Parquet lets BigQuery read only the columns a query uses; CSV is read in full.
- Hive-style folders become partition columns, and filters on them skip files.

## Exercise

Add a zone lookup external table over `taxi/zones/taxi_zone_lookup.csv`, and find the ten pickup zones with the most trips in January, by name. How many bytes did the join process, and from which table?

## Next steps

- Next tutorial: [Create a BigLake table](create-a-biglake-table.md)
- All tutorials for this stage: [Stage 1: Storage and the data lake](README.md#stage-1-storage-and-the-data-lake)
- Learning path: [Google Cloud for data engineers](../../../../learning-paths/gcp-data-engineer.md#stage-1-storage-and-the-data-lake), stage 1

## Sources

- [Introduction to external tables](https://docs.cloud.google.com/bigquery/docs/external-tables)
- [Create Cloud Storage external tables](https://docs.cloud.google.com/bigquery/docs/external-data-cloud-storage)
- [Use externally partitioned data](https://docs.cloud.google.com/bigquery/docs/hive-partitioned-queries)
- [JOBS view](https://docs.cloud.google.com/bigquery/docs/information-schema-jobs)
