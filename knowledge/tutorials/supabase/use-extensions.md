---
description: List the PostgreSQL extensions that Supabase offers, use pg_trgm to speed up a text search, get an index suggestion from index_advisor, and enable extensions through migrations.
owner: Claude
status: draft
level: intermediate
topics: [supabase, postgresql, performance]
last_reviewed:
---

# Use extensions

Supabase offers more than 50 PostgreSQL extensions, ready to turn on. In this tutorial you use two that help with performance, and learn to enable them so that every environment gets them.

> **Status: draft.** Checked in December 2026 on a local Supabase (CLI 3.7.0, PostgreSQL 17.12): all steps. The numbers are from that run.

## What you will have at the end

- A text search that uses an index
- An index suggestion for a slow query
- An extension that is part of a migration

Allow about 30 minutes.

## Prerequisites

- [Speed up queries with RLS](speed-up-rls-queries.md), with 100,000 notes in the local database

No cost.

## Step 1: See what is available

```bash
psql "$LOCAL_DB"
```

```sql
select name, default_version, installed_version, left(comment, 60) as comment
from pg_available_extensions
order by installed_version is null, name;
```

Extensions with an `installed_version` are already on, such as `pg_stat_statements`. You can turn on any other in the list. If one isn't listed, you can't install it, because you aren't a superuser. **Check this before you plan to move a database to Supabase.**

## Step 2: Measure a text search

```sql
explain (analyze, costs off)
select id from public.notes where body ilike '%c4ca42%';
```

```text
Seq Scan on notes (actual time=0.016..120.994 rows=1 loops=1)
  Filter: (body ~~* '%c4ca42%'::text)
  Rows Removed by Filter: 100001
Execution Time: 121.015 ms
```

A normal index can't help when the search text starts with `%`.

## Step 3: Turn on pg_trgm

`pg_trgm` splits text into groups of three letters, and can index them:

```sql
create extension if not exists pg_trgm with schema extensions;

create index concurrently notes_body_trgm_idx
  on public.notes using gin (body extensions.gin_trgm_ops);
```

Put extensions in the schema `extensions`, not in `public`. Otherwise their functions show up in your web API.

Run the query from step 2 again:

```text
Bitmap Heap Scan on notes (actual time=0.116..0.119 rows=1 loops=1)
  ->  Bitmap Index Scan on notes_body_trgm_idx (actual time=0.107..0.107 rows=2 loops=1)
Execution Time: 0.137 ms
```

The price is a large index that makes every write slower. Compare the sizes:

```sql
select indexrelname, pg_size_pretty(pg_relation_size(indexrelid))
from pg_stat_user_indexes where relname = 'notes';
```

## Step 4: Ask index_advisor

`index_advisor` tries imaginary indexes for a query, and tells you which one would help:

```sql
create extension if not exists index_advisor with schema extensions cascade;

select index_statements, total_cost_before, total_cost_after
from extensions.index_advisor('select id from public.notes where created_at > now()');
```

```text
                     index_statements                      | total_cost_before | total_cost_after
-----------------------------------------------------------+-------------------+------------------
 {"CREATE INDEX ON public.notes USING btree (created_at)"} | 2786.53           | 8.22
```

`cascade` also turned on `hypopg`, which it needs. Treat the answer as a suggestion: it looks at one query, and doesn't count the cost for writes.

## Step 5: Put the extension in a migration

What you turn on by hand is missing in every other environment. Create a migration:

```bash
supabase migration new add_note_search </dev/null
```

```sql
create extension if not exists pg_trgm with schema extensions;
create index if not exists notes_body_trgm_idx
  on public.notes using gin (body extensions.gin_trgm_ops);
```

```bash
supabase db reset
supabase test db
psql "$LOCAL_DB" -c "\dx"
```

`pg_trgm` is there after the reset, and `index_advisor` is gone, because you only tried it by hand. Commit the migration if you want to keep it, or delete the file and reset again.

## Three extensions to know

| Extension | For | Watch out for |
|---|---|---|
| `pg_cron` | Jobs on a schedule, inside the database | A failed job is silent. Check `cron.job_run_details`. |
| `vector` | Search by meaning, for AI features | Indexes need a lot of memory |
| `postgis` | Maps and distances | Check it first when you plan a major upgrade |

## What you learned

- You can use only the extensions that Supabase offers.
- Create them in the schema `extensions`, through a migration.
- A trigram index makes `ilike '%text%'` fast, and writes slower.

## Exercise

Pick a database you know, and run `\dx` there. Is every extension available on Supabase? For one that isn't, write down what the application would lose.

## Next steps

- Next stage: [Stage 5: Running in production](../../../learning-paths/supabase.md#stage-5-running-in-production), in the learning path
- All tutorials for this stage: [Stage 4: Connections and performance](README.md#stage-4-connections-and-performance)
- Learning path: [Supabase](../../../learning-paths/supabase.md#stage-4-connections-and-performance), stage 4

## Sources

- [Extensions](https://supabase.com/docs/guides/database/extensions)
- [index_advisor](https://supabase.com/docs/guides/database/extensions/index_advisor)
- [PostgreSQL: pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html)
