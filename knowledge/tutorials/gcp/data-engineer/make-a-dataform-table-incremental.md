---
description: Change a Dataform table to incremental with a unique key, so each run processes only the newest month and merges it, and prove that a second run gives the same result.
owner: Claude
status: draft
level: intermediate
topics: [gcp, analytics, performance]
last_reviewed:
---

# Make a Dataform table incremental

`trips_clean` is rebuilt from all the loaded data on every run. With years of history, that wastes time and money. An **incremental** table processes only new data and merges it in. In this tutorial you make `trips_clean` incremental, and check that it stays correct.

> **Status: draft.** Based on the Google Cloud documentation, checked in December 2026. The steps have not yet been run end to end.

## What you will have at the end

- `trips_clean` as an incremental table with the unique key `trip_key`
- A second run that changes nothing, and processes far fewer bytes
- A new month loaded by the function from stage 3, and merged by the next run

Allow about 30 minutes.

## Prerequisites

- [Build a Dataform pipeline](build-a-dataform-pipeline.md)

Incremental runs read less, so they cost less.

## Step 1: Change the config

In the `dev` workspace, change the top of `definitions/trips_clean.sqlx`:

```sql
config {
  type: "incremental",
  uniqueKey: ["trip_key"],
  description: "Deduplicated trips with a key and pickup zone names",
  bigquery: {
    partitionBy: "DATETIME_TRUNC(pickup_at, MONTH)",
    clusterBy: ["pickup_zone_id"]
  },
  assertions: {
    uniqueKey: ["trip_key"],
    nonNull: ["trip_key", "pickup_at", "total_amount"]
  }
}
```

With `uniqueKey`, Dataform writes new rows with a `MERGE`: a row whose key already exists is updated, a new key is inserted. Running twice can't duplicate rows.

## Step 2: Process only the newest month

Add a condition to the `WHERE` clause inside `keyed`, after `AND t.dropoff_at > t.pickup_at`:

```sql
    ${when(incremental(),
      `AND t.pickup_at >= (SELECT DATETIME_TRUNC(MAX(pickup_at), MONTH) FROM ${self()})`)}
```

- `when(incremental(), ...)` adds the condition only on incremental runs, not when the table is first built.
- `${self()}` is the table itself. The condition reprocesses the newest month already in the table, and everything after it. The newest month may have been reloaded by the function, so it is safer to include it.

## Step 3: Rebuild once, then run normally

The table was created as a normal table. Rebuild it as incremental: **Start execution > Actions > trips_clean**, tick **Run with full refresh**, and run.

Then run all actions again, **without** full refresh. Compare the two runs' bytes:

```sql
SELECT creation_time, statement_type, ROUND(total_bytes_processed / POW(1024, 2)) AS mb
FROM `region-europe-west1`.INFORMATION_SCHEMA.JOBS_BY_PROJECT
WHERE creation_time > TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 1 HOUR)
  AND user_email LIKE 'dataform-runner@%'
  AND statement_type IN ('CREATE_TABLE_AS_SELECT', 'MERGE')
ORDER BY creation_time DESC;
```

The `MERGE` of the incremental run reads one month; the full refresh read all of them.

## Step 4: Check that a second run changes nothing

```sql
SELECT COUNT(*) AS rows, SUM(total_amount) AS total FROM taxi_curated.trips_clean;
```

Run all actions again, and repeat the query. Both numbers are the same: rerunning is safe.

## Step 5: Load a new month and run again

Convert and upload June, as you did for May in [Load files when they arrive](load-files-when-they-arrive.md). The function loads it into `taxi.trips`. Then run all actions in Dataform, and check:

```sql
SELECT DATETIME_TRUNC(pickup_at, MONTH) AS month, COUNT(*) AS trips
FROM taxi_curated.trips_clean GROUP BY month ORDER BY month;
```

June is there, and only May and June were processed.

## Step 6: Know the trade-offs

- An incremental table only sees what its condition selects. If an **old** month is reloaded, run with full refresh, or widen the condition.
- Keep a full refresh possible: the raw data in `taxi` and the lake is what makes that safe.
- Commit the change when you are happy with it.

## What you learned

- Incremental tables process only new data; `uniqueKey` makes them merge instead of append.
- `when(incremental(), ...)` and `self()` write the condition for incremental runs.
- Reloads of old data need a full refresh.

## Exercise

Make `daily_zone_revenue` incremental too, with `uniqueKey: ["trip_date", "pickup_zone_id"]`, reprocessing only the days of the newest month. Run it twice and check that nothing changes.

## Next steps

- Next tutorial: [Merge changes into a table](merge-changes-into-a-table.md)
- All tutorials for this stage: [Stage 5: Transformation and orchestration](README.md#stage-5-transformation-and-orchestration)
- Learning path: [Google Cloud for data engineers](../../../../learning-paths/gcp-data-engineer.md#stage-5-transformation-and-orchestration), stage 5

## Sources

- [Configure an incremental table](https://docs.cloud.google.com/dataform/docs/create-tables#configure-incremental-table)
- [Dataform core reference: incremental tables](https://docs.cloud.google.com/dataform/docs/reference/dataform-core-reference)
