---
description: Load Parquet files from Cloud Storage into a partitioned and clustered BigQuery table with bq load, and reload one month by replacing its partition so reruns never create duplicates.
owner: Claude
status: draft
level: intermediate
topics: [gcp, analytics]
last_reviewed:
---

# Load files into BigQuery

External tables read files at query time. For data you query often, **load** it into native BigQuery tables: queries are faster, partitioning and clustering work fully, and loading is free. In this tutorial you load the taxi trips and make the load safe to rerun.

> **Status: draft.** Based on the Google Cloud documentation, checked in December 2026. The steps have not yet been run end to end.

## What you will have at the end

- A dataset, `taxi`, in `europe-west1`
- A table, `taxi.trips`, partitioned by month of pickup and clustered by pickup zone, with January to March loaded
- A reload of January that replaces the month instead of adding it twice

Allow about 30 minutes.

## Prerequisites

- The [stage 1 tutorials](README.md#stage-1-storage-and-the-data-lake), with clean Parquet files for January to March in `gs://$DEV_PROJECT-lake-clean/taxi/trips/`

Load jobs are free when they use the shared slot pool. You pay for storage: about 300 MB, a few cents a month.

## Step 1: Create the dataset and table

Create the table first, so you control the partitioning and clustering:

```bash
gcloud config configurations activate learn-dev
export DEV_PROJECT=$(gcloud config get-value project)
bq --location=europe-west1 mk --dataset $DEV_PROJECT:taxi
```

```sql
CREATE TABLE taxi.trips (
  vendor_id INT64,
  pickup_at DATETIME,
  dropoff_at DATETIME,
  passenger_count INT64,
  trip_distance FLOAT64,
  pickup_zone_id INT64,
  dropoff_zone_id INT64,
  payment_type INT64,
  fare_amount NUMERIC,
  tip_amount NUMERIC,
  total_amount NUMERIC
)
PARTITION BY DATETIME_TRUNC(pickup_at, MONTH)
CLUSTER BY pickup_zone_id;
```

The pickup and dropoff times are `DATETIME`, with no time zone: they are New York local times, and the Parquet files store them that way. Use `TIMESTAMP` for moments in UTC, such as event times from applications.

## Step 2: Load one month

```bash
bq load \
  --source_format=PARQUET \
  taxi.trips \
  "gs://$DEV_PROJECT-lake-clean/taxi/trips/year=2024/month=01/*.parquet"

bq query --use_legacy_sql=false \
  'SELECT DATETIME_TRUNC(pickup_at, MONTH) AS month, COUNT(*) FROM taxi.trips GROUP BY month'
```

Parquet files carry their schema, so `bq load` matches columns by name. The default **write disposition** is `WRITE_APPEND`: rows are added.

## Step 3: See the duplicate problem

Run the same load again, then count:

```bash
bq load --source_format=PARQUET taxi.trips \
  "gs://$DEV_PROJECT-lake-clean/taxi/trips/year=2024/month=01/*.parquet"
bq query --use_legacy_sql=false 'SELECT COUNT(*) FROM taxi.trips'
```

January is now in the table twice. Pipelines get rerun: after a failure, a fix, or by mistake. A load must give the same result however many times it runs. This is called being **idempotent**.

## Step 4: Replace a partition instead

Load into one partition with a **partition decorator** (`$YYYYMM` for monthly partitions) and `--replace`. Only that partition is overwritten:

```bash
bq load --source_format=PARQUET --replace \
  'taxi.trips$202401' \
  "gs://$DEV_PROJECT-lake-clean/taxi/trips/year=2024/month=01/*.parquet"

bq query --use_legacy_sql=false 'SELECT COUNT(*) FROM taxi.trips'
```

The count is back to one copy. Every row in the file must belong to that partition, which is why the clean files contain one month each.

Load February and March the same way:

```bash
for m in 02 03; do
  bq load --source_format=PARQUET --replace "taxi.trips\$2024$m" \
    "gs://$DEV_PROJECT-lake-clean/taxi/trips/year=2024/month=$m/*.parquet"
done
```

If you didn't make clean files for February and March in stage 1, do the exercise in [Convert CSV to Parquet](convert-csv-to-parquet.md) first.

## Step 5: Look at the load jobs

```bash
bq ls -j -n 5
bq show -j JOB_ID
```

Each load job shows the files read, rows loaded, and any errors. For CSV and JSON, use `--max_bad_records` to allow a few bad rows, and read them in the job's errors.

## What you learned

- Load jobs are free, and fastest with typed formats such as Parquet and Avro.
- Appending the same file twice duplicates data.
- Replacing a partition with a decorator and `--replace` makes loads idempotent.

## Exercise

Load the zone lookup CSV from the raw zone into `taxi.zones`, with `--autodetect` and `--skip_leading_rows=1`, using `--replace` so it is safe to rerun. Then find the five busiest pickup zones by name.

## Next steps

- Next tutorial: [Handle schema changes](handle-schema-changes.md)
- All tutorials for this stage: [Stage 3: Batch ingestion](README.md#stage-3-batch-ingestion)
- Learning path: [Google Cloud for data engineers](../../../../learning-paths/gcp-data-engineer.md#stage-3-batch-ingestion), stage 3

## Sources

- [Introduction to loading data](https://docs.cloud.google.com/bigquery/docs/loading-data)
- [Load Parquet data from Cloud Storage](https://docs.cloud.google.com/bigquery/docs/loading-data-cloud-storage-parquet)
- [Write data to a specific partition](https://docs.cloud.google.com/bigquery/docs/managing-partitioned-table-data#write-to-partition)
