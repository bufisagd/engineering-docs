---
description: Create an Apache Iceberg managed table in BigQuery that stores its Parquet data and metadata in your own Cloud Storage bucket, fill and change it with SQL, and export its metadata for other engines.
owner: Claude
status: draft
level: beginner
topics: [gcp, analytics, storage]
last_reviewed:
---

# Create an Iceberg table

Plain files in a bucket have no transactions, no safe updates, and no record of their schema. **Apache Iceberg** adds those on top of Parquet files, as an open format that many engines read. In this tutorial BigQuery writes an Iceberg table into your own bucket.

> **Status: draft.** Based on the Google Cloud documentation and the Apache Iceberg documentation, checked in December 2026. The steps have not yet been run end to end.

## What you will have at the end

- An Iceberg managed table, `lake.trips_daily`, with its files in `gs://$DEV_PROJECT-lake-curated/trips_daily/`
- Rows inserted and updated with SQL, and the files that changed
- Iceberg metadata exported, so other engines can read the table

Allow about 30 minutes.

## Prerequisites

- [Create a BigLake table](create-a-biglake-table.md)

The table holds a few thousand rows.

## Step 1: Understand Iceberg

An Iceberg table is:

- **Data files**, usually Parquet
- **Metadata files** that list which data files belong to each version (snapshot) of the table, and the schema

Because a change writes new files and then switches the metadata in one step, readers always see a whole version. That gives transactions, schema changes, and reading old versions, on plain object storage.

In BigQuery, an **Iceberg managed table** is written by BigQuery, which also compacts its files, and stored in your bucket.

## Step 2: Let the connection write to the curated bucket

The connection needs to create and delete objects, not only read them:

```bash
gcloud config configurations activate learn-dev
export DEV_PROJECT=$(gcloud config get-value project)
CONN_SA=$(bq show --format=json --connection $DEV_PROJECT.europe-west1.lake-conn \
  | python3 -c "import json,sys; print(json.load(sys.stdin)['cloudResource']['serviceAccountId'])")

gcloud storage buckets add-iam-policy-binding gs://$DEV_PROJECT-lake-curated \
  --member=serviceAccount:$CONN_SA --role=roles/storage.objectAdmin
```

## Step 3: Create the table

```sql
CREATE TABLE lake.trips_daily (
  trip_date DATE,
  pickup_zone_id INT64,
  trips INT64,
  revenue NUMERIC
)
CLUSTER BY trip_date
WITH CONNECTION `europe-west1.lake-conn`
OPTIONS (
  file_format = 'PARQUET',
  table_format = 'ICEBERG',
  storage_uri = 'gs://jdoe-learn-dev-4821-lake-curated/trips_daily'
);
```

Replace the project ID. Some types, such as `JSON`, `BIGNUMERIC`, and `GEOGRAPHY`, aren't supported in Iceberg managed tables.

## Step 4: Fill it from the clean zone

```sql
INSERT INTO lake.trips_daily
SELECT
  DATE(pickup_at),
  pickup_zone_id,
  COUNT(*),
  CAST(SUM(total_amount) AS NUMERIC)
FROM lake.trips
WHERE year = 2024 AND month = 1
GROUP BY 1, 2;

SELECT COUNT(*) AS rows, MIN(trip_date), MAX(trip_date) FROM lake.trips_daily;
```

Look at the files BigQuery wrote:

```bash
gcloud storage ls --recursive gs://$DEV_PROJECT-lake-curated/trips_daily/ | head -20
```

You see Parquet data files. BigQuery keeps the table's metadata itself, and exports it on request (step 6).

## Step 5: Change rows safely

Updates and deletes work as on any BigQuery table:

```sql
UPDATE lake.trips_daily SET revenue = 0 WHERE pickup_zone_id = 264;
DELETE FROM lake.trips_daily WHERE trip_date = '2024-01-01';
SELECT COUNT(*) FROM lake.trips_daily;
```

On plain Parquet files, you would have to rewrite files by hand, and readers could see half-written results. Iceberg writes new files and switches to them in one step.

Don't change or delete the table's files directly in the bucket. That can break the table.

## Step 6: Export the metadata for other engines

```sql
EXPORT TABLE METADATA FROM lake.trips_daily;
```

```bash
gcloud storage ls --recursive gs://$DEV_PROJECT-lake-curated/trips_daily/ | grep -i metadata
```

The table's folder now has Iceberg metadata files, such as a `metadata.json` file that points to the current snapshot. A Spark job, or another engine that reads Iceberg, can open the table from there, or through the **BigLake metastore**, a shared Iceberg catalog. You use Spark in stage 3.

## What you learned

- Iceberg adds versions, transactions, and schemas on top of Parquet files.
- BigQuery can write and manage Iceberg tables in your own bucket, with normal SQL.
- Exported metadata lets other engines read the same table.

## Exercise

Insert February's rows into `lake.trips_daily`, export the metadata again, and compare the metadata files before and after. What do the new files represent?

## Next steps

- Next stage: [Stage 2: BigQuery as the warehouse](README.md#stage-2-bigquery-as-the-warehouse)
- All tutorials for this stage: [Stage 1: Storage and the data lake](README.md#stage-1-storage-and-the-data-lake)
- Learning path: [Google Cloud for data engineers](../../../../learning-paths/gcp-data-engineer.md#stage-1-storage-and-the-data-lake), stage 1

## Sources

- [Apache Iceberg managed tables](https://docs.cloud.google.com/bigquery/docs/iceberg-tables)
- [Apache Iceberg documentation](https://iceberg.apache.org/docs/latest/)
- [BigLake metastore](https://docs.cloud.google.com/bigquery/docs/about-blms)
