---
description: Convert a CSV file to Parquet with DuckDB, compare file size and query speed, write typed and compressed Parquet to the clean zone of a data lake, and learn when Avro fits better.
owner: Claude
status: draft
level: beginner
topics: [gcp, analytics, storage]
last_reviewed:
---

# Convert CSV to Parquet

Many systems export CSV. It is easy to read for people and slow for analytics: every query reads every column, and every value is text. **Parquet** stores data by column, with types and compression. In this tutorial you convert CSV to Parquet and measure the difference.

> **Status: draft.** Based on the Google Cloud documentation and the DuckDB documentation, checked in December 2026. The steps have not yet been run end to end.

## What you will have at the end

- A CSV export of January's trips, as a source system might send it, in the raw zone
- The same data converted to compressed Parquet in the clean zone, with typed columns
- Numbers for file size and query time, CSV against Parquet

Allow about 30 minutes.

## Prerequisites

- [Organize a data lake bucket](organize-a-data-lake-bucket.md)

The CSV file is about 300 MB in storage, less than 0.01 US dollars a month.

## Step 1: Install DuckDB

DuckDB is a small database that runs in your terminal and reads CSV and Parquet directly:

```bash
python3 -m venv ~/lake-venv
~/lake-venv/bin/pip install duckdb
~/lake-venv/bin/python -c "import duckdb; print(duckdb.__version__)"
```

## Step 2: Make a CSV export

Pretend a source system sends January as CSV. Create it from the Parquet file:

```bash
cd ~/lake-data
~/lake-venv/bin/python - <<'PY'
import duckdb
duckdb.sql("""
  COPY (SELECT * FROM 'yellow_tripdata_2024-01.parquet')
  TO 'yellow_tripdata_2024-01.csv' (HEADER, DELIMITER ',')
""")
PY
ls -lh yellow_tripdata_2024-01.*
```

The CSV is several times bigger than the Parquet file with the same rows. Upload it to the raw zone, as if it had arrived:

```bash
export DEV_PROJECT=$(gcloud config get-value project)
gcloud storage cp yellow_tripdata_2024-01.csv gs://$DEV_PROJECT-lake-raw/taxi/yellow_csv/year=2024/month=01/
```

## Step 3: Compare query speed

```bash
~/lake-venv/bin/python - <<'PY'
import duckdb, time
for f in ['yellow_tripdata_2024-01.csv', 'yellow_tripdata_2024-01.parquet']:
    t = time.time()
    r = duckdb.sql(f"SELECT avg(trip_distance) FROM '{f}'").fetchone()
    print(f, round(r[0], 3), round(time.time() - t, 2), 's')
PY
```

The Parquet query is much faster: it reads one column, already typed. The CSV query reads and parses every value of every row.

## Step 4: Convert CSV to clean Parquet

A real conversion does more than change the format. It sets types, fixes names, and drops obviously bad rows:

```bash
~/lake-venv/bin/python - <<'PY'
import duckdb
duckdb.sql("""
  COPY (
    SELECT
      CAST(VendorID AS INTEGER)                   AS vendor_id,
      CAST(tpep_pickup_datetime AS TIMESTAMP)     AS pickup_at,
      CAST(tpep_dropoff_datetime AS TIMESTAMP)    AS dropoff_at,
      CAST(passenger_count AS INTEGER)            AS passenger_count,
      CAST(trip_distance AS DOUBLE)               AS trip_distance,
      CAST(PULocationID AS INTEGER)               AS pickup_zone_id,
      CAST(DOLocationID AS INTEGER)               AS dropoff_zone_id,
      CAST(payment_type AS INTEGER)               AS payment_type,
      CAST(fare_amount AS DECIMAL(10,2))          AS fare_amount,
      CAST(tip_amount AS DECIMAL(10,2))           AS tip_amount,
      CAST(total_amount AS DECIMAL(10,2))         AS total_amount
    FROM read_csv('yellow_tripdata_2024-01.csv', header = true)
    WHERE tpep_pickup_datetime >= '2024-01-01' AND tpep_pickup_datetime < '2024-02-01'
      AND trip_distance >= 0
  ) TO 'trips_2024-01.parquet' (FORMAT parquet, COMPRESSION zstd)
""")
print(duckdb.sql("DESCRIBE SELECT * FROM 'trips_2024-01.parquet'"))
PY
ls -lh trips_2024-01.parquet

gcloud storage cp trips_2024-01.parquet gs://$DEV_PROJECT-lake-clean/taxi/trips/year=2024/month=01/
```

- Names in `snake_case` and clear types make the clean zone easy to use.
- The `WHERE` clause drops trips outside the month and negative distances, which the raw data contains.
- `zstd` compression is small and fast to read.

## Step 5: Know when to choose Avro

| Format | Layout | Good for |
|---|---|---|
| CSV, JSON | Rows, text | Exchanging with people and old systems |
| **Parquet** | Columns, typed, compressed | Analytics: read a few columns of many rows |
| **Avro** | Rows, typed, schema stored in the file | Streaming and loading: write whole records quickly, with schema changes |

BigQuery loads Parquet and Avro fastest, because types are in the file. For a lake you query, prefer Parquet.

## What you learned

- Parquet is columnar, typed, and compressed: smaller files and much faster analytic queries than CSV.
- A conversion to the clean zone also sets types and names, and filters bad rows.
- Avro suits row-by-row writing and loading; Parquet suits analytics.

## Exercise

Convert February and March the same way, using the Parquet files from the raw zone as the source instead of CSV, and upload them to the clean zone. Why is that conversion simpler?

## Next steps

- Next tutorial: [Query files with external tables](query-files-with-external-tables.md)
- All tutorials for this stage: [Stage 1: Storage and the data lake](README.md#stage-1-storage-and-the-data-lake)
- Learning path: [Google Cloud for data engineers](../../../../learning-paths/gcp-data-engineer.md#stage-1-storage-and-the-data-lake), stage 1

## Sources

- [Load Parquet data from Cloud Storage](https://docs.cloud.google.com/bigquery/docs/loading-data-cloud-storage-parquet)
- [Load Avro data from Cloud Storage](https://docs.cloud.google.com/bigquery/docs/loading-data-cloud-storage-avro)
- [DuckDB: Parquet files](https://duckdb.org/docs/stable/data/parquet/overview)
- [Apache Parquet](https://parquet.apache.org/docs/)
