---
description: Use ANALYZE, VACUUM, REINDEX, and autovacuum on a practice table in PostgreSQL 18, and see what one forgotten transaction does.
owner: Claude
status: draft
level: intermediate
topics: [postgresql, vacuum, performance]
last_reviewed:
---

# Maintain tables

In this tutorial you see what each kind of maintenance is good for, by first leaving it out. In [Explore a running server](explore-running-server.md) you saw that `VACUUM` makes space reusable. Now you see what stops it, and what else a table needs.

> **Status: draft.** The SQL was tested in December 2026 on PostgreSQL 18.7 on Ubuntu. Not yet run on RHEL. Use a disposable machine, not a production server.

Allow about 35 minutes.

## What you will have at the end

- A wrong estimate of the planner, corrected with `ANALYZE`
- Proof that one forgotten transaction stops the cleanup
- A bloated index, rebuilt while the table stays in use

## Prerequisites

- [Explore a running server](explore-running-server.md)
- Two terminals. Call them **A** and **B**, and connect in both:

```bash
psql -h localhost -U shop_user -d shop
```

## Step 1: Create a table without maintenance

In A, create support tickets. Only one in a thousand is open:

```sql
CREATE TABLE tickets (ticket_id int PRIMARY KEY, status text)
WITH (autovacuum_enabled = off);

INSERT INTO tickets
SELECT g, CASE WHEN g % 1000 = 0 THEN 'open' ELSE 'closed' END
FROM generate_series(1, 200000) AS g;
```

You turned autovacuum off only to see the effects. Never do this on a real table.

## Step 2: ANALYZE: help the planner

```sql
EXPLAIN SELECT * FROM tickets WHERE status = 'closed';
```

Find `rows=` in the first line. The planner expects about a thousand rows, but there are 199,800. It has no statistics, so it guesses. Collect them, and look again:

```sql
ANALYZE tickets;
EXPLAIN SELECT * FROM tickets WHERE status = 'closed';
```

Now the estimate is close to the truth. With wrong estimates, PostgreSQL chooses slow plans. This is why you run `ANALYZE` after you load a lot of data.

## Step 3: Meet the forgotten transaction

In B, open a transaction that only reads, and leave it open:

```sql
BEGIN ISOLATION LEVEL REPEATABLE READ;
SELECT count(*) FROM orders;
```

It doesn't even use `tickets`. In A, change all tickets, and clean up:

```sql
UPDATE tickets SET status = status;
VACUUM (VERBOSE) tickets;
```

Find the first line that begins with `tuples:`

```text
tuples: 0 removed, 400000 remain, 200000 are dead but not yet removable
```

Vacuum ran, and could remove nothing, because the transaction in B might still look at the old versions. Now type `COMMIT;` in B, and vacuum again in A:

```sql
VACUUM (VERBOSE) tickets;
```

```text
tuples: 200000 removed, 200000 remain, 0 are dead but not yet removable
```

## Step 4: REINDEX: rebuild an index

Compare the table and its index:

```sql
SELECT pg_size_pretty(pg_relation_size('tickets'))      AS table_size,
       pg_size_pretty(pg_relation_size('tickets_pkey')) AS index_size;
```

The index has grown too, because it got an entry for each new version. Rebuild it:

```sql
REINDEX INDEX CONCURRENTLY tickets_pkey;
SELECT pg_size_pretty(pg_relation_size('tickets_pkey')) AS index_size;
```

It is about half as big. With `CONCURRENTLY`, others can read and write in the meantime.

Indexes rarely need this. Do it when you measured bloat, not every week.

## Step 5: Let autovacuum do it

Turn it on again, and change enough rows:

```sql
ALTER TABLE tickets RESET (autovacuum_enabled);
UPDATE tickets SET status = status WHERE ticket_id <= 100000;

SELECT n_live_tup, n_dead_tup, last_autovacuum, last_autoanalyze
FROM pg_stat_user_tables
WHERE relname = 'tickets';
```

Repeat only the last query every 20 seconds. In `psql`, `\watch 20` does this for you, and Ctrl+C stops it. Within about a minute, `n_dead_tup` drops to `0`, and both times are filled. Nobody had to do anything.

## Step 6: Clean up

```sql
DROP TABLE tickets;
```

## What you learned

| Command | Good for |
|---|---|
| `ANALYZE` | Correct estimates, and therefore good plans |
| `VACUUM` | Reuse of the space of old versions, unless an old transaction prevents it |
| `REINDEX CONCURRENTLY` | A bloated or damaged index |
| Autovacuum | The first two, automatically |

## Exercise

Predict first, then test: 100,000 rows changed in step 5. After how many changes would autovacuum have started for this table? Use the formula in the [operations reference](../../references/postgresql/operations-reference.md#vacuum).

## Next steps

- Next tutorial: [Change server settings](change-server-settings.md)
- Understand it: [Row versions and vacuum](../../explanations/postgresql/mvcc-and-vacuum.md)
- Do it on a real server: [Check routine maintenance](../../how-to/postgresql/check-routine-maintenance.md)
- All tutorials for this stage: [Stage 3: How PostgreSQL works](README.md#stage-3-how-postgresql-works)
- Learning path: [PostgreSQL DBA](../../../learning-paths/postgresql-dba.md#stage-3-how-postgresql-works), stage 3

## Sources

- [Routine vacuuming](https://www.postgresql.org/docs/18/routine-vacuuming.html), [Routine reindexing](https://www.postgresql.org/docs/18/routine-reindex.html)
