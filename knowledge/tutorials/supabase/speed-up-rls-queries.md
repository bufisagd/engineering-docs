---
description: Measure what a row level security policy costs on 100,000 rows in a local Supabase database, and fix it with an index and a better policy.
owner: Claude
status: draft
level: intermediate
topics: [supabase, postgresql, performance]
last_reviewed:
---

# Speed up queries with RLS

A policy is a hidden `where` clause on every query. On a big table, a badly written one is slow for every user. In this tutorial you load 100,000 notes and measure three versions of the same policy.

> **Status: draft.** Checked in December 2026 on a local Supabase (CLI 3.7.0, PostgreSQL 17.12): steps 1 to 6, except the push to a hosted project. The numbers are from that run.

## What you will have at the end

- Three plans for the same query
- An index in a migration, ready to deploy

Allow about 40 minutes.

## Prerequisites

- The `notes-app` project from stage 3, running locally

No cost.

## Step 1: Load 100,000 notes

```bash
cd notes-app
export LOCAL_DB='postgresql://postgres:postgres@127.0.0.1:54322/postgres'
supabase db reset
psql "$LOCAL_DB"
```

Create 1,000 invented users with 100 notes each:

```sql
insert into auth.users (id, email)
select ('00000000-0000-0000-0000-' || lpad(n::text, 12, '0'))::uuid, 'user' || n || '@example.com'
from generate_series(1, 1000) as n;

insert into public.notes (user_id, body, created_at)
select ('00000000-0000-0000-0000-' || lpad((1 + n % 1000)::text, 12, '0'))::uuid,
       'Note ' || n || ' ' || md5(n::text),
       now() - n * interval '1 minute'
from generate_series(1, 100000) as n;

analyze public.notes;
```

## Step 2: Measure as a user

As `postgres` you bypass RLS, and measure the wrong thing. Play user 42 instead, and ask for the 20 newest notes:

```sql
begin;
set local role authenticated;
set local request.jwt.claims = '{"sub":"00000000-0000-0000-0000-000000000042","role":"authenticated"}';
explain (analyze, buffers)
  select id, body from public.notes order by created_at desc limit 20;
rollback;
```

The important lines:

```text
->  Seq Scan on notes (... rows=100 loops=1)
      Filter: ((InitPlan 1).col1 = user_id)
      Rows Removed by Filter: 99902
Buffers: shared hit=1334
Execution Time: 6.127 ms
```

You didn't write a filter, but the plan has one: the policy. PostgreSQL read the whole table and threw away 99,902 rows. Save these lines for your mentor.

## Step 3: See why the policy says `(select auth.uid())`

Remove the `select` from the policy, and run step 2 again:

```sql
alter policy "Users read own notes" on public.notes using (auth.uid() = user_id);
```

```text
Execution Time: 112.655 ms
```

That is about 18 times slower. Without `select`, PostgreSQL reads the user ID from the request again **for every row**. With it, PostgreSQL does that once, which the plan shows as `InitPlan`. Put the good version back:

```sql
alter policy "Users read own notes" on public.notes using ((select auth.uid()) = user_id);
```

## Step 4: Add an index

The policy filters on `user_id`, and the query sorts by `created_at`. One index covers both:

```sql
create index concurrently notes_user_id_created_at_idx
  on public.notes (user_id, created_at desc);
```

Run step 2 again:

```text
->  Index Scan using notes_user_id_created_at_idx on notes (... rows=20 loops=1)
      Index Cond: (user_id = (InitPlan 1).col1)
Buffers: shared hit=23
Execution Time: 0.059 ms
```

## Step 5: Compare

| Version | Time | Buffers read |
|---|---|---|
| `auth.uid()`, no index | 112.7 ms | 1,334 |
| `(select auth.uid())`, no index | 6.1 ms | 1,334 |
| `(select auth.uid())`, with index | 0.06 ms | 23 |

Your times will differ, but the pattern stays the same. The buffers are the better number to compare, because they don't depend on how busy the computer is.

The web roles have a time limit: 3 seconds for `anon`, and 8 seconds for `authenticated`. As the table grows, a slow policy first makes the app slow, and then makes requests fail.

## Step 6: Put the index in a migration

```bash
supabase migration new add_notes_index </dev/null
```

Put this line in the new file:

```sql
create index if not exists notes_user_id_created_at_idx on public.notes (user_id, created_at desc);
```

```bash
supabase db reset
supabase test db
git add supabase
git commit -m "Add index for note policies"
supabase db push --dry-run --remote
supabase db push --remote
```

A plain `create index` blocks writes to the table while it runs. On a big production table, first run `create index concurrently` by hand with the same name. The migration then finds the index and does nothing, because of `if not exists`.

## What you learned

- A policy is a filter on every query. Index the columns it uses.
- Write `(select auth.uid())`, so that the function runs once.
- Measure as the user, with `set local role`, not as `postgres`.

## Exercise

Load the notes again. Is the index used for `select count(*) from public.notes` as user 42? And as `postgres`? Explain the difference.

## Next steps

- Next tutorial: [Inspect the database](inspect-the-database.md)
- All tutorials for this stage: [Stage 4: Connections and performance](README.md#stage-4-connections-and-performance)
- Learning path: [Supabase](../../../learning-paths/supabase.md#stage-4-connections-and-performance), stage 4

## Sources

- [RLS performance](https://supabase.com/docs/guides/database/postgres/row-level-security-performance)
- [Query optimization](https://supabase.com/docs/guides/database/query-optimization)
- [Timeouts](https://supabase.com/docs/guides/database/postgres/timeouts)
