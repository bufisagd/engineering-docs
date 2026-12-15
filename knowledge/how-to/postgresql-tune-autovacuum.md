---
description: Make autovacuum run earlier or faster in PostgreSQL 18, for one busy table or the whole server.
owner: Claude
status: draft
level: advanced
topics: [postgresql, vacuum, performance, configuration]
last_reviewed:
---

# Tune autovacuum in PostgreSQL

**Use case:** dead tuples keep building up on a large or busy table, although nothing is holding vacuum back.

**Outcome:** autovacuum keeps up with the changes.

> **Status: draft.** Written for PostgreSQL 18. The SQL was tested on version 16, except for `total_autovacuum_time`, which is new in 18. Validate on a test system before production use.

## Scope and prerequisites

- You have followed [Control table bloat](postgresql-control-table-bloat.md). Tuning does not help while an old transaction or slot holds vacuum back.
- The table owner for step 1, a superuser for step 2

The examples use a table named `orders`.

## 1. Vacuum a busy table more often

With the default scale factor of 0.2, a table with 100 million rows collects about 20 million dead tuples before it is vacuumed. For large, busy tables, use a lower value:

```sql
ALTER TABLE orders SET (
    autovacuum_vacuum_scale_factor = 0.02,
    autovacuum_vacuum_threshold    = 1000
);
```

Vacuum now starts after about 2% of the rows have changed. To undo it:

```sql
ALTER TABLE orders RESET (autovacuum_vacuum_scale_factor, autovacuum_vacuum_threshold);
```

## 2. Let more tables be vacuumed at once

If *many* tables wait for a vacuum at once, all workers may be busy. Since version 18, you can add workers without a restart, up to `autovacuum_worker_slots` (normally 16):

```sql
ALTER SYSTEM SET autovacuum_max_workers = 5;
SELECT pg_reload_conf();
```

The workers share one I/O cost budget, so adding more does not raise the total speed by itself. If vacuums run constantly and still fall behind, also raise `autovacuum_vacuum_cost_limit`, provided that your storage has capacity to spare.

## 3. Validate

Over the next hours or days, run:

```sql
SELECT relname, n_live_tup, n_dead_tup, last_autovacuum, autovacuum_count,
       round(total_autovacuum_time::numeric / 1000, 1) AS autovacuum_seconds
FROM pg_stat_user_tables
WHERE relname = 'orders';
```

Success looks like this:

- `last_autovacuum` is recent and `autovacuum_count` increases
- `n_dead_tup` stays near your new target
- `autovacuum_seconds` does not rise so fast that a worker is always busy with this table

Also watch storage load. If vacuum now slows down queries, lower `autovacuum_vacuum_cost_limit` again.

## Risks and recovery notes

- More frequent vacuums mean more I/O. Change one table or one setting at a time, and watch the effect.
- Each worker can use up to `autovacuum_work_mem`, so more workers need more memory.
- Do not turn autovacuum off to reduce load. Dead tuples then build up, and wraparound protection will eventually start it anyway.

## Related

- [Row versions and vacuum](../explanations/postgresql-mvcc-and-vacuum.md)
- [Vacuum settings and defaults](../references/postgresql-operations-reference.md#vacuum)
- [Official documentation: vacuuming settings](https://www.postgresql.org/docs/18/runtime-config-vacuum.html)
