---
description: Use the BigQuery MERGE statement to apply inserts, updates, and deletes from a staging table to a target table in one step, and prove that running it twice gives the same result.
owner: Claude
status: draft
level: intermediate
topics: [gcp, analytics]
last_reviewed:
---

# Merge changes into a table

Sources often send changes: new rows, changed rows, sometimes deleted rows. `INSERT` alone duplicates rows when a job reruns. **`MERGE`** compares a source with a target by key and inserts, updates, or deletes in one statement. In this tutorial you apply a batch of changes to a zone table, twice.

> **Status: draft.** Based on the Google Cloud documentation, checked in December 2026. The steps have not yet been run end to end.

## What you will have at the end

- A target table, `taxi_curated.zones`, and a staging table of changes
- One `MERGE` that inserts, updates, and deletes
- Proof that running the `MERGE` twice changes nothing the second time

Allow about 25 minutes.

## Prerequisites

- [Make a Dataform table incremental](make-a-dataform-table-incremental.md)

The tables are tiny.

## Step 1: Create the target

```sql
CREATE OR REPLACE TABLE taxi_curated.zones AS
SELECT location_id, borough, zone, service_zone, CURRENT_TIMESTAMP() AS updated_at
FROM taxi.zones_beam;

SELECT COUNT(*) FROM taxi_curated.zones;
```

## Step 2: Receive a batch of changes

A source sends its full current list of zones each day. Today's list has one renamed zone, one new zone, and one zone that no longer exists:

Create it as a staging table in `taxi_curated`:

```sql
CREATE OR REPLACE TABLE taxi_curated.zones_staging AS
SELECT location_id, borough,
       IF(location_id = 4, 'Alphabet City (East Village)', zone) AS zone,
       service_zone
FROM taxi.zones_beam
WHERE location_id != 7                                  -- this zone was removed
UNION ALL
SELECT 999, 'Manhattan', 'Test New Zone', 'Yellow Zone'; -- this zone is new
```

## Step 3: Merge

```sql
MERGE taxi_curated.zones AS t
USING taxi_curated.zones_staging AS s
ON t.location_id = s.location_id
WHEN MATCHED AND (
       t.borough IS DISTINCT FROM s.borough
    OR t.zone IS DISTINCT FROM s.zone
    OR t.service_zone IS DISTINCT FROM s.service_zone) THEN
  UPDATE SET borough = s.borough, zone = s.zone, service_zone = s.service_zone,
             updated_at = CURRENT_TIMESTAMP()
WHEN NOT MATCHED BY TARGET THEN
  INSERT (location_id, borough, zone, service_zone, updated_at)
  VALUES (s.location_id, s.borough, s.zone, s.service_zone, CURRENT_TIMESTAMP())
WHEN NOT MATCHED BY SOURCE THEN
  DELETE;
```

The console shows the number of rows affected: 3. One updated, one inserted, one deleted.

- The `AND (... IS DISTINCT FROM ...)` condition updates only rows that really changed. `IS DISTINCT FROM` treats two `NULL` values as equal.
- `NOT MATCHED BY SOURCE ... DELETE` is only right when the source sends the **full** list. For a source that sends only changes, leave it out, and handle deletes with a flag column.

## Step 4: Run it again

Run the same `MERGE` a second time. Rows affected: 0. The target already matches the source, so nothing changes, and `updated_at` keeps its values. A job that runs twice gives the same result.

## Step 5: Merge only part of a big table

On a large, partitioned target, limit the `MERGE` to the partitions the source touches, so it doesn't scan the whole table. Add a filter on the partition column in the `ON` clause, for example:

```sql
ON t.trip_key = s.trip_key
   AND t.pickup_at >= '2024-06-01'
```

Dataform's incremental tables generate this kind of `MERGE` for you.

## Step 6: Clean up

```sql
DROP TABLE taxi_curated.zones_staging;
```

## What you learned

- `MERGE` inserts, updates, and deletes by key in one statement.
- Update only rows that changed, and use `IS DISTINCT FROM` for columns that can be `NULL`.
- Delete with `NOT MATCHED BY SOURCE` only when the source is complete.

## Exercise

Change the `MERGE` so a removed zone is not deleted but marked, with a new column `is_active` set to `FALSE`. Run it twice and check the result.

## Next steps

- Next tutorial: [Keep history with SCD type 2](keep-history-with-scd-type-2.md)
- All tutorials for this stage: [Stage 5: Transformation and orchestration](README.md#stage-5-transformation-and-orchestration)
- Learning path: [Google Cloud for data engineers](../../../../learning-paths/gcp-data-engineer.md#stage-5-transformation-and-orchestration), stage 5

## Sources

- [MERGE statement](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/dml-syntax#merge_statement)
- [Update partitioned table data using DML](https://docs.cloud.google.com/bigquery/docs/using-dml-with-partitioned-tables)
