---
description: Find out why dead tuples accumulate in PostgreSQL 18, remove the cause, and vacuum the table.
owner: Claude
status: draft
level: intermediate
topics: [postgresql, vacuum, performance, troubleshooting]
last_reviewed:
---

# Control table bloat in PostgreSQL

**Use case:** a table keeps growing although its row count is stable, or queries on a frequently updated table become slower over time.

**Outcome:** you find out why dead tuples accumulate, remove the cause, and let vacuum catch up.

> **Status: draft.** Written for PostgreSQL 18. Queries were tested on version 16. Validate on a test system before production use.

## Scope and prerequisites

- A superuser, or the table owner plus `pg_read_all_stats`
- A connection to the database that contains the table

The examples use a table named `orders`.

## 1. Find tables with many dead tuples

```sql
SELECT relname, n_live_tup, n_dead_tup,
       round(100.0 * n_dead_tup / nullif(n_live_tup + n_dead_tup, 0), 1) AS dead_pct,
       last_vacuum, last_autovacuum, autovacuum_count,
       pg_size_pretty(pg_total_relation_size(relid)) AS total_size
FROM pg_stat_user_tables
ORDER BY n_dead_tup DESC
LIMIT 10;
```

These counts are estimates. Up to about 20% dead tuples is normal with default settings, because that is roughly when autovacuum starts.

Dead tuples are not the same as bloat. After a vacuum, the dead tuples are gone, but the file may still be large and mostly empty. To measure that, use the `pgstattuple` extension (from `postgresql18-contrib`):

```sql
CREATE EXTENSION IF NOT EXISTS pgstattuple;
SELECT dead_tuple_percent, approx_free_percent
FROM pgstattuple_approx('orders');
```

## 2. Check what holds vacuum back

Vacuum cannot remove versions that an old snapshot might still need. **Tuning does not help until you remove the cause.**

```sql
-- Long transactions
SELECT pid, usename, state, now() - xact_start AS xact_age,
       age(backend_xmin) AS xmin_age, left(query, 60) AS query
FROM pg_stat_activity
WHERE backend_xmin IS NOT NULL
ORDER BY age(backend_xmin) DESC
LIMIT 5;

-- Replication slots
SELECT slot_name, active, age(xmin) AS xmin_age, age(catalog_xmin) AS catalog_xmin_age
FROM pg_replication_slots;

-- Forgotten prepared transactions
SELECT gid, prepared, owner, database FROM pg_prepared_xacts ORDER BY prepared;

-- Standbys that use hot_standby_feedback
SELECT application_name, age(backend_xmin) AS xmin_age
FROM pg_stat_replication;
```

Resolve what you find. For sessions, follow [Resolve blocking sessions](postgresql-resolve-blocking-sessions.md), steps 3 and 4.

## 3. Vacuum the table now

```sql
VACUUM (VERBOSE, ANALYZE) orders;
```

This runs alongside normal reads and writes, but adds I/O load. In the output, find the number of tuples that are `dead but not yet removable`. If it is high, go back to step 2.

## 4. Validate

Run the query from step 1 again. `n_dead_tup` should now be close to zero, and `last_vacuum` should be recent.

Check again over the next days:

| What you see | What to do |
|---|---|
| `dead_pct` stays low and the size is stable | Nothing. The problem is solved. |
| Dead tuples build up again and nothing holds vacuum back | [Tune autovacuum](postgresql-tune-autovacuum.md) (advanced) |
| The file is still far larger than its data needs | [Reclaim table space](postgresql-reclaim-table-space.md) (advanced) |

## Risks and recovery notes

- A manual vacuum adds I/O load. On a busy server, run it at a quiet time.
- A vacuum can be cancelled safely. The table stays intact, but some of the work has to be repeated.
- Ending a session to release an old snapshot loses its uncommitted work.

## Related

- [Why dead tuples exist](../explanations/postgresql-mvcc-and-vacuum.md)
- [Vacuum terms and defaults](../references/postgresql-operations-reference.md#vacuum)
- [Official documentation: routine vacuuming](https://www.postgresql.org/docs/18/routine-vacuuming.html)
