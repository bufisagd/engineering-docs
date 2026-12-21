---
description: Follow the ELT pattern in BigQuery, building a deduplicated, cleaned trips table and a daily summary from loaded data with SQL, and choose between views and tables.
owner: Claude
status: draft
level: intermediate
topics: [gcp, analytics, data-modeling]
last_reviewed:
---

# Transform with SQL in BigQuery

In **ELT** (extract, load, transform), you load raw data first, then transform it inside the warehouse with SQL. BigQuery is fast and scales, so there is no need for a separate transformation server. In this tutorial you build the cleaned and curated layers by hand. The next tutorials turn this into a proper pipeline.

> **Status: draft.** Based on the Google Cloud documentation, checked in December 2026. The steps have not yet been run end to end.

## What you will have at the end

- A dataset, `taxi_curated`, in `europe-west1`
- `taxi_curated.trips_clean`: deduplicated trips with a key and zone names
- `taxi_curated.daily_zone_revenue`: one row per day and pickup zone
- A view, and the reason it isn't always the right choice

Allow about 30 minutes.

## Prerequisites

- The [stage 3 tutorials](README.md#stage-3-batch-ingestion)

The tables are a few hundred MB; queries stay within the free tier.

## Step 1: Plan the layers

| Layer | Dataset | Built by |
|---|---|---|
| Loaded (raw) | `taxi` | Load jobs from stage 3 |
| Cleaned | `taxi_curated.trips_clean` | SQL: types, keys, duplicates, joins |
| Curated | `taxi_curated.daily_zone_revenue` | SQL: business summaries |

```bash
gcloud config configurations activate learn-dev
export DEV_PROJECT=$(gcloud config get-value project)
bq --location=europe-west1 mk --dataset $DEV_PROJECT:taxi_curated
```

## Step 2: Build the cleaned table

The source has no trip ID, and contains some exact duplicates. Build a key from the columns that identify a trip, and keep one row per key:

```sql
CREATE OR REPLACE TABLE taxi_curated.trips_clean
PARTITION BY DATETIME_TRUNC(pickup_at, MONTH)
CLUSTER BY pickup_zone_id
AS
WITH keyed AS (
  SELECT
    FARM_FINGERPRINT(CONCAT(
      CAST(t.vendor_id AS STRING), '|', CAST(t.pickup_at AS STRING), '|',
      CAST(t.dropoff_at AS STRING), '|', CAST(t.pickup_zone_id AS STRING), '|',
      CAST(t.dropoff_zone_id AS STRING), '|', CAST(t.total_amount AS STRING))) AS trip_key,
    t.* EXCEPT (congestion_surcharge),
    z.borough AS pickup_borough,
    z.zone    AS pickup_zone
  FROM taxi.trips AS t
  LEFT JOIN taxi.zones_beam AS z ON z.location_id = t.pickup_zone_id
  WHERE t.trip_distance > 0
    AND t.total_amount >= 0
    AND t.dropoff_at > t.pickup_at
)
SELECT * FROM keyed
WHERE TRUE
QUALIFY ROW_NUMBER() OVER (PARTITION BY trip_key ORDER BY pickup_at) = 1;
```

- `FARM_FINGERPRINT` turns the identifying columns into one `INT64` key.
- `QUALIFY` filters on a window function: one row per key. The `WHERE TRUE` is there because BigQuery has required a `WHERE`, `GROUP BY`, or `HAVING` next to `QUALIFY`.
- If you didn't add `congestion_surcharge` in stage 3, remove the `EXCEPT` part.

Check for duplicates and lost rows:

```sql
SELECT
  (SELECT COUNT(*) FROM taxi.trips) AS loaded,
  COUNT(*) AS cleaned,
  COUNT(DISTINCT trip_key) AS keys
FROM taxi_curated.trips_clean;
```

`cleaned` equals `keys`. The difference from `loaded` is the rows you filtered or deduplicated; write down why each kind was removed.

## Step 3: Build the summary

```sql
CREATE OR REPLACE TABLE taxi_curated.daily_zone_revenue
PARTITION BY trip_date
AS
SELECT
  DATE(pickup_at) AS trip_date,
  pickup_zone_id,
  ANY_VALUE(pickup_zone) AS pickup_zone,
  COUNT(*) AS trips,
  SUM(total_amount) AS revenue,
  ROUND(AVG(trip_distance), 2) AS avg_distance
FROM taxi_curated.trips_clean
GROUP BY trip_date, pickup_zone_id;
```

## Step 4: Compare a view

```sql
CREATE OR REPLACE VIEW taxi_curated.daily_zone_revenue_v AS
SELECT DATE(pickup_at) AS trip_date, pickup_zone_id, COUNT(*) AS trips, SUM(total_amount) AS revenue
FROM taxi_curated.trips_clean
GROUP BY trip_date, pickup_zone_id;
```

Dry-run the same filter on the table and on the view:

```bash
bq query --use_legacy_sql=false --dry_run \
  "SELECT SUM(revenue) FROM taxi_curated.daily_zone_revenue WHERE trip_date = '2024-02-14'"
bq query --use_legacy_sql=false --dry_run \
  "SELECT SUM(revenue) FROM taxi_curated.daily_zone_revenue_v WHERE trip_date = '2024-02-14'"
```

A view reruns its query every time; the table was computed once. Views are good for logic that must always be current and is cheap; tables for results read often.

## Step 5: See what is missing

This works, but:

- The order matters: `trips_clean` must be built before `daily_zone_revenue`. Nothing records that.
- Every run rebuilds everything, even months that didn't change.
- Nothing tests the result before people use it.
- The SQL lives in your console history, not in version control.

Dataform fixes all four. That is the next tutorial.

## What you learned

- ELT transforms data inside BigQuery with SQL, after loading.
- Build keys and remove duplicates in the cleaned layer, and record why rows were removed.
- Use tables for results read often, and views for cheap logic that must stay current.

## Exercise

Add a curated table `taxi_curated.monthly_borough_revenue` with revenue, trips, and average tip percentage per month and borough. Which table should it read from, and why?

## Next steps

- Next tutorial: [Build a Dataform pipeline](build-a-dataform-pipeline.md)
- All tutorials for this stage: [Stage 5: Transformation and orchestration](README.md#stage-5-transformation-and-orchestration)
- Learning path: [Google Cloud for data engineers](../../../../learning-paths/gcp-data-engineer.md#stage-5-transformation-and-orchestration), stage 5

## Sources

- [Load, transform, and export data](https://docs.cloud.google.com/bigquery/docs/load-transform-export-intro)
- [QUALIFY clause](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/query-syntax#qualify_clause)
- [Introduction to views](https://docs.cloud.google.com/bigquery/docs/views-intro)
