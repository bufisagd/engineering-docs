---
description: Build a type 2 slowly changing customer dimension in BigQuery that keeps every old address with validity dates, update it with one MERGE, and query it as of any date.
owner: Claude
status: draft
level: intermediate
topics: [gcp, analytics, data-modeling]
last_reviewed:
---

# Keep history with SCD type 2

A customer moves from Berlin to Paris. Should last year's orders now count as sales in Paris? Usually not. A **type 2 slowly changing dimension** (SCD) keeps a new row for each version of a customer, with the dates it was valid. In this tutorial you build one for the shop's customers.

> **Status: draft.** Based on the Google Cloud documentation and the Kimball dimensional modeling techniques, checked in December 2026. The steps have not yet been run end to end.

## What you will have at the end

- `shop.dim_customer`, with `valid_from`, `valid_to`, and `is_current` columns
- A batch of address changes applied with one `MERGE`, keeping the old rows
- A query that finds a customer's city on any date

Allow about 35 minutes.

## Prerequisites

- [Merge changes into a table](merge-changes-into-a-table.md)
- The `shop` dataset from [stage 2](README.md#stage-2-bigquery-as-the-warehouse), in `US`

The tables are small.

## Step 1: Know the SCD types

| Type | On change | History |
|---|---|---|
| 1 | Overwrite the value | None |
| **2** | Close the current row and add a new one | Full |
| 3 | Keep the previous value in an extra column | One step |

Type 2 is the most common when history matters, such as addresses, prices, or sales regions.

## Step 2: Create the dimension

```sql
CREATE OR REPLACE TABLE shop.dim_customer AS
SELECT
  GENERATE_UUID() AS customer_key,
  id AS user_id,
  city,
  state,
  country,
  TIMESTAMP '2000-01-01' AS valid_from,
  CAST(NULL AS TIMESTAMP) AS valid_to,
  TRUE AS is_current
FROM shop.users;
```

- `customer_key` is a **surrogate key**: one per version. Fact rows point to the version that was current when they happened.
- `user_id` is the **natural key** from the source: the same for all versions of a customer.

## Step 3: Receive a snapshot with changes

The source sends its current customer list. Simulate some moves:

```sql
CREATE OR REPLACE TABLE shop.users_snapshot AS
SELECT id AS user_id,
       IF(MOD(id, 500) = 0, 'Paris', city)     AS city,
       IF(MOD(id, 500) = 0, 'Ile-de-France', state) AS state,
       IF(MOD(id, 500) = 0, 'France', country) AS country
FROM shop.users;
```

Every user whose ID is a multiple of 500 "moved" to Paris.

## Step 4: Apply the changes with one MERGE

```sql
MERGE shop.dim_customer AS t
USING (
  -- Every snapshot row, matched to its current version by user_id
  SELECT s.user_id AS merge_key, s.* FROM shop.users_snapshot AS s
  UNION ALL
  -- Changed customers once more, with no key, so they are inserted as new versions
  SELECT CAST(NULL AS INT64) AS merge_key, s.*
  FROM shop.users_snapshot AS s
  JOIN shop.dim_customer AS d
    ON d.user_id = s.user_id AND d.is_current
  WHERE d.city IS DISTINCT FROM s.city
     OR d.state IS DISTINCT FROM s.state
     OR d.country IS DISTINCT FROM s.country
) AS src
ON t.user_id = src.merge_key AND t.is_current
WHEN MATCHED AND (
     t.city IS DISTINCT FROM src.city
  OR t.state IS DISTINCT FROM src.state
  OR t.country IS DISTINCT FROM src.country) THEN
  UPDATE SET valid_to = CURRENT_TIMESTAMP(), is_current = FALSE
WHEN NOT MATCHED THEN
  INSERT (customer_key, user_id, city, state, country, valid_from, valid_to, is_current)
  VALUES (GENERATE_UUID(), src.user_id, src.city, src.state, src.country,
          CURRENT_TIMESTAMP(), NULL, TRUE);
```

How it works:

- Each changed customer appears twice in the source. The copy **with** a key matches the current row, which is closed. The copy **without** a key matches nothing, so it is inserted as the new current row.
- New customers in the snapshot match nothing, and are inserted.
- Unchanged customers match, but the change condition is false, so nothing happens.

## Step 5: Check the history

```sql
SELECT user_id, city, country, valid_from, valid_to, is_current
FROM shop.dim_customer
WHERE user_id = 500
ORDER BY valid_from;
```

Two rows: the old city, closed now, and Paris, current. Find the city on a given date:

```sql
SELECT user_id, city
FROM shop.dim_customer
WHERE user_id = 500
  AND valid_from <= TIMESTAMP '2025-06-01'
  AND (valid_to IS NULL OR valid_to > TIMESTAMP '2025-06-01');
```

## Step 6: Run it again

Run the `MERGE` a second time. Nothing changes: every customer's current row already matches the snapshot. Check that each customer has exactly one current row:

```sql
SELECT user_id, COUNT(*) FROM shop.dim_customer WHERE is_current GROUP BY user_id HAVING COUNT(*) > 1;
```

No rows: the dimension is consistent.

## What you learned

- Type 2 keeps one row per version, with validity dates and a current flag.
- A surrogate key identifies a version; the natural key identifies the customer.
- One `MERGE` with a doubled source closes old versions and inserts new ones, and is safe to rerun.

## Exercise

Write the query that joins `shop.order_items` to `shop.dim_customer` on the version that was current when each item was ordered, and compare revenue by country with a join on the current version only.

## Next steps

- Next tutorial: [Schedule queries and workflows](schedule-queries-and-workflows.md)
- All tutorials for this stage: [Stage 5: Transformation and orchestration](README.md#stage-5-transformation-and-orchestration)
- Learning path: [Google Cloud for data engineers](../../../../learning-paths/gcp-data-engineer.md#stage-5-transformation-and-orchestration), stage 5

## Sources

- [Kimball dimensional modeling techniques](https://www.kimballgroup.com/data-warehouse-business-intelligence-resources/kimball-techniques/dimensional-modeling-techniques/)
- [MERGE statement](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/dml-syntax#merge_statement)
