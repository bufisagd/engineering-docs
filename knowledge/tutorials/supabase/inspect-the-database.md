---
description: Use the inspection commands of the Supabase CLI and SQL views to find table bloat, blocking sessions, unused indexes, and expensive queries.
owner: Claude
status: draft
level: intermediate
topics: [supabase, postgresql, troubleshooting]
last_reviewed:
---

# Inspect the database

The CLI can answer the usual questions about a database that feels slow: what is big, what is blocked, and what costs the most time. In this tutorial you create each problem, and then find it.

> **Status: draft.** Checked in December 2026 on a local Supabase (CLI 3.7.0, PostgreSQL 17.12): all steps, except the dashboard.

## What you will have at the end

- A bloated table, found and measured
- A blocking session, found with the CLI and with SQL
- A short list of checks for a slow database

Allow about 35 minutes.

## Prerequisites

- [Speed up queries with RLS](speed-up-rls-queries.md)

No cost.

All commands here use your local database. Add `--remote` to inspect the linked project.

## Step 1: Load data and look at the sizes

Repeat step 1 of the [previous tutorial](speed-up-rls-queries.md#step-1-load-100000-notes) if you reset the database since. Then:

```bash
supabase inspect db table-stats
supabase inspect db index-stats
```

`table-stats` shows the size of each table, its indexes, and how often it was read completely (**Seq scans**). `index-stats` shows how often each index was used, and has a column **Unused**.

Don't drop an index only because it is unused here. The counters start again after a statistics reset, and an index can be needed by a report that runs once a month, or by a constraint.

## Step 2: Create bloat and find it

An update writes a new version of the row and leaves the old one behind. Change every note:

```bash
psql "$LOCAL_DB" -c "update public.notes set body = body || ' (edited)'"
psql "$LOCAL_DB" -c "select n_live_tup, n_dead_tup from pg_stat_user_tables where relname = 'notes'"
```

There are now about as many dead rows as live ones. Vacuum makes their space available again, and the statistics show the result:

```bash
psql "$LOCAL_DB" -c "vacuum analyze public.notes"
supabase inspect db vacuum-stats
supabase inspect db bloat
```

```text
Type  | Name         | Bloat | Waste
table | public.notes | 2.2   | 12 MB
```

The table is about twice as big as its data needs. That is normal after such an update: vacuum lets PostgreSQL **reuse** the space, but doesn't give it back to the disk. See [Control table bloat](../../how-to/postgresql/control-table-bloat.md) for what to do about it.

## Step 3: Create a blocked session and find it

In a first terminal, start a transaction and leave it open:

```sql
begin;
update public.notes set body = 'locked' where id = 1;
```

In a second terminal, change the same row. The command hangs:

```bash
psql "$LOCAL_DB" -c "update public.notes set body = 'waiting' where id = 1"
```

In a third terminal, look:

```bash
supabase inspect db blocking
```

You see the blocked statement, the blocking statement, and the process ID (`pid`) of both. The same in SQL, which also works in the dashboard:

```sql
select pid, state, wait_event_type, pg_blocking_pids(pid) as blocked_by, left(query, 45) as query
from pg_stat_activity
where datname = current_database() and backend_type = 'client backend' and pid <> pg_backend_pid();
```

The session with `wait_event_type` `Lock` is the victim. The number in `blocked_by` is the one to look at.

Type `rollback;` in the first terminal. The second one continues at once. On a real system, find the owner of a blocking session before you end it. See [Resolve blocking sessions](../../how-to/postgresql/resolve-blocking-sessions.md).

## Step 4: Find expensive queries

Supabase turns on `pg_stat_statements` in every project:

```bash
supabase inspect db outliers
supabase inspect db calls
```

`outliers` sorts by total time, and `calls` by how often a query ran. Start with the total time: a query of 5 ms that runs a million times costs more than one report of 10 seconds. In the dashboard, the same data is under **Observability > Query Performance**.

## Step 5: Your checklist for "the database is slow"

1. `blocking`: is someone waiting for a lock?
2. `long-running-queries`: is something running right now?
3. `outliers`: which queries cost the most time?
4. `table-stats`: is a big table read completely, again and again?
5. `bloat` and `vacuum-stats`: does vacuum keep up?

> Older guides use commands such as `cache-hit`, `unused-indexes`, and `table-sizes`. CLI version 3 still has them, but marks them as deprecated. Use the commands above.

## What you learned

- `supabase inspect db` works on the local database, or on the hosted one with `--remote`.
- Check locks first, then running queries, then the most expensive queries.
- Vacuum makes space reusable. It doesn't shrink the table.

## Exercise

Run the checklist on your hosted project with `--remote`. Write one sentence for each result. Is there anything you can't explain?

## Next steps

- Next tutorial: [Monitor with logs and metrics](monitor-with-logs-and-metrics.md)
- All tutorials for this stage: [Stage 4: Connections and performance](README.md#stage-4-connections-and-performance)
- Learning path: [Supabase](../../../learning-paths/supabase.md#stage-4-connections-and-performance), stage 4

## Sources

- [Inspect the database](https://supabase.com/docs/guides/observability/inspect)
- [Connection management: blocked queries](https://supabase.com/docs/guides/database/connection-management)
- [pg_stat_statements](https://supabase.com/docs/guides/database/extensions/pg_stat_statements)
