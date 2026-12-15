---
description: Shrink a bloated table or index in PostgreSQL 18 and return the space to the operating system.
owner: Claude
status: draft
level: advanced
topics: [postgresql, vacuum, storage]
last_reviewed:
---

# Reclaim table space in PostgreSQL

**Use case:** a one-off event, such as a mass delete, left a table or index file that is mostly empty, and you need the disk space back.

**Outcome:** the file is rebuilt at its smallest size.

> **Status: draft.** Written for PostgreSQL 18. The SQL was tested on version 16. Validate on a test system before production use.

Most tables reuse their free space, so you usually do not need this. If the table will grow back to the same size, leave it as it is.

## Scope and prerequisites

- You have followed [Control table bloat](postgresql-control-table-bloat.md), so that the bloat does not simply return
- The table owner or a superuser
- Free disk space for a second copy of the table or index
- For a table: an approved maintenance window

The examples use a table named `orders`.

## 1. Find out what is bloated

```sql
CREATE EXTENSION IF NOT EXISTS pgstattuple;

SELECT pg_size_pretty(pg_relation_size('orders')) AS table_size,
       round(approx_free_percent::numeric, 1)     AS free_pct
FROM pgstattuple_approx('orders');

SELECT pg_size_pretty(pg_relation_size('orders_pkey')) AS index_size,
       avg_leaf_density
FROM pgstatindex('orders_pkey');
```

- A high `free_pct` means that much of the table file is empty: go to step 3.
- B-tree indexes are normally built about 90% full. A much lower `avg_leaf_density` means that the index is bloated: go to step 2.

## 2. Rebuild an index

The table stays in use during this command:

```sql
REINDEX INDEX CONCURRENTLY orders_pkey;
```

If it fails, it can leave an invalid index whose name ends in `_ccnew`. Drop that index and try again.

## 3. Rebuild a table

> **Warning:** `VACUUM FULL` blocks **all** access to the table, including reads, until it finishes. Use an approved maintenance window.

```sql
SET lock_timeout = '5s';
VACUUM (FULL, ANALYZE) orders;
```

`lock_timeout` makes the command give up if it cannot get the lock quickly, instead of making other queries wait behind it. This also rebuilds all indexes on the table, so step 2 is then not needed.

If you must stop it, cancel the command. The original table stays intact.

## 4. Validate

Run the queries from step 1 again. The size and `free_pct` should be lower, or `avg_leaf_density` higher. Then check that no invalid index is left:

```sql
SELECT indexrelid::regclass AS invalid_index
FROM pg_index
WHERE NOT indisvalid;
```

This should return no rows.

## Risks and recovery notes

- `VACUUM FULL` blocks all access to the table for as long as it runs. Try it on a copy first to learn how long it takes.
- Both rebuilds temporarily need space for a second copy. If the disk fills up, the command fails and the original stays intact.
- Both generate a lot of WAL, so standbys may fall behind for a while.

## Related

- [Storage internals](../explanations/postgresql-storage-internals.md)
- [Official documentation: VACUUM](https://www.postgresql.org/docs/18/sql-vacuum.html)
- [Official documentation: REINDEX](https://www.postgresql.org/docs/18/sql-reindex.html)
