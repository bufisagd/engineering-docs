---
description: Let a BigQuery load job add a new column that appeared in the source files, add and relax columns with SQL, and learn which schema changes need a new table.
owner: Claude
status: draft
level: intermediate
topics: [gcp, analytics]
last_reviewed:
---

# Handle schema changes

Sources change. One day the files have a new column, and the load fails. In this tutorial you let the load accept the new column, and learn which changes BigQuery can make in place.

> **Status: draft.** Based on the Google Cloud documentation, checked in December 2026. The steps have not yet been run end to end.

## What you will have at the end

- A new clean file for April with an extra column, `airport_fee`
- That file loaded into `taxi.trips`, with the column added automatically
- A list of safe and unsafe schema changes

Allow about 25 minutes.

## Prerequisites

- [Load files into BigQuery](load-files-into-bigquery.md)
- DuckDB in `~/lake-venv`, from [Convert CSV to Parquet](convert-csv-to-parquet.md)

The new file adds a few MB of storage.

## Step 1: Make a file with a new column

Download April, and convert it with one more column than before:

```bash
cd ~/lake-data
curl -sSO https://d37ci6vzurychx.cloudfront.net/trip-data/yellow_tripdata_2024-04.parquet
~/lake-venv/bin/python - <<'PY'
import duckdb
duckdb.sql("""
  COPY (
    SELECT
      CAST(VendorID AS INTEGER) AS vendor_id,
      tpep_pickup_datetime AS pickup_at, tpep_dropoff_datetime AS dropoff_at,
      CAST(passenger_count AS INTEGER) AS passenger_count, trip_distance,
      CAST(PULocationID AS INTEGER) AS pickup_zone_id, CAST(DOLocationID AS INTEGER) AS dropoff_zone_id,
      CAST(payment_type AS INTEGER) AS payment_type,
      CAST(fare_amount AS DECIMAL(10,2)) AS fare_amount, CAST(tip_amount AS DECIMAL(10,2)) AS tip_amount,
      CAST(total_amount AS DECIMAL(10,2)) AS total_amount,
      CAST(Airport_fee AS DECIMAL(10,2)) AS airport_fee
    FROM 'yellow_tripdata_2024-04.parquet'
    WHERE tpep_pickup_datetime >= '2024-04-01' AND tpep_pickup_datetime < '2024-05-01'
  ) TO 'trips_2024-04.parquet' (FORMAT parquet, COMPRESSION zstd)
""")
PY
export DEV_PROJECT=$(gcloud config get-value project)
gcloud storage cp trips_2024-04.parquet gs://$DEV_PROJECT-lake-clean/taxi/trips/year=2024/month=04/
```

If DuckDB says `Airport_fee` doesn't exist, check the column name with `DESCRIBE SELECT * FROM 'yellow_tripdata_2024-04.parquet'`; the source has changed its spelling before.

## Step 2: Try a normal load

```bash
bq load --source_format=PARQUET --replace 'taxi.trips$202404' \
  "gs://$DEV_PROJECT-lake-clean/taxi/trips/year=2024/month=04/*.parquet"
```

It fails: the file has a column the table doesn't.

## Step 3: Allow the new column

```bash
bq load --source_format=PARQUET --replace \
  --schema_update_option=ALLOW_FIELD_ADDITION \
  'taxi.trips$202404' \
  "gs://$DEV_PROJECT-lake-clean/taxi/trips/year=2024/month=04/*.parquet"

bq show --schema --format=prettyjson taxi.trips | tail -8
```

```sql
SELECT DATETIME_TRUNC(pickup_at, MONTH) AS month, COUNTIF(airport_fee IS NULL) AS no_fee, COUNT(*) AS trips
FROM taxi.trips GROUP BY month ORDER BY month;
```

`airport_fee` was added as a nullable column. Older months have `NULL` in it.

Pipelines that load files from sources you don't control should usually pass `ALLOW_FIELD_ADDITION`, and alert someone when the schema changes.

## Step 4: Change a schema with SQL

Some changes you make yourself:

```sql
ALTER TABLE taxi.trips ADD COLUMN IF NOT EXISTS congestion_surcharge NUMERIC;
ALTER TABLE taxi.trips ALTER COLUMN congestion_surcharge SET OPTIONS (description = 'Added 2024, from the source files');
```

## Step 5: Know what can and can't change in place

| Change | In place? |
|---|---|
| Add a nullable column | Yes |
| Relax `REQUIRED` to `NULLABLE` | Yes (`ALLOW_FIELD_RELAXATION` in loads) |
| Widen a type, such as `INT64` to `NUMERIC` | Yes, with `ALTER COLUMN ... SET DATA TYPE`, for allowed pairs |
| Rename a column | Yes, with `ALTER TABLE ... RENAME COLUMN` |
| Drop a column | Yes, with `ALTER TABLE ... DROP COLUMN` |
| Narrow a type, or change to an unrelated type | No: create a new table with `CREATE TABLE ... AS SELECT` and casts |

Renames and drops break every query and report that uses the old name. Agree on them with the people who use the table.

## What you learned

- Loads fail on unexpected columns unless you allow field addition.
- New columns are nullable; old rows get `NULL`.
- Some changes need a new table; plan them with the table's users.

## Exercise

Create a file for May where `passenger_count` is a `DOUBLE` instead of an integer. Try to load it, and read the error. How would your pipeline handle this: fail and alert, or cast in the cleaning step?

## Next steps

- Next tutorial: [Schedule a data transfer](schedule-a-data-transfer.md)
- All tutorials for this stage: [Stage 3: Batch ingestion](README.md#stage-3-batch-ingestion)
- Learning path: [Google Cloud for data engineers](../../../../learning-paths/gcp-data-engineer.md#stage-3-batch-ingestion), stage 3

## Sources

- [Modify table schemas](https://docs.cloud.google.com/bigquery/docs/managing-table-schemas)
- [Change column data types](https://docs.cloud.google.com/bigquery/docs/managing-table-schemas#change_a_columns_data_type)
- [bq load reference](https://docs.cloud.google.com/bigquery/docs/reference/bq-cli-reference#bq_load)
