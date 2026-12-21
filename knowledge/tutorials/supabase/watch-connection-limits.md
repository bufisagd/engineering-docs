---
description: Find out who uses the connections of a Supabase database, serve 60 clients through the transaction pooler with pgbench, and choose a pool size.
owner: Claude
status: draft
level: intermediate
topics: [supabase, postgresql, performance]
last_reviewed:
---

# Watch the connection limits

A small Supabase project allows 60 database connections, and Supabase's own services use some of them. In this tutorial you count them, and see how the pooler serves many clients with few connections.

> **Status: draft.** Checked in December 2026 on a local Supabase (CLI 3.7.0, PostgreSQL 17.12): the queries and the load test, with the local pooler and shorter runs. Limits for hosted projects come from the Supabase documentation.

## What you will have at the end

- A query that shows who uses your connections
- A measurement of 60 clients on a small pool

Allow about 30 minutes.

## Prerequisites

- [Choose a connection type](choose-a-connection.md), with `TX_URL`
- `pgbench`

No cost.

## Step 1: Find the limit

```bash
source ~/.supabase-learn.env
psql "$DB_URL" -c "show max_connections"
```

On the smallest sizes (Nano and Micro), these are the defaults:

| Limit | Value |
|---|---|
| Database connections | 60 |
| Clients that can connect to the pooler | 200 |
| Pool size: database connections the pooler opens | 15 |

## Step 2: See who is connected

```sql
select usename, count(*)
from pg_stat_activity
where usename is not null
group by usename
order by count(*) desc;
```

| User | Who it is |
|---|---|
| `authenticator` | The Data API |
| `supabase_admin` | Monitoring and Realtime |
| `supabase_auth_admin`, `supabase_storage_admin` | Auth and Storage |
| `postgres` | Your tools, the dashboard, and apps that use this login |

You can't give all 60 connections to your app: these services take theirs from the same total.

## Step 3: Send 60 clients through the pooler

Write a small script for `pgbench` that keeps a connection busy for 50 milliseconds:

```bash
echo 'select pg_sleep(0.05);' > sleep.sql
pgbench -n -c 60 -j 2 -T 30 -f sleep.sql "$TX_URL"
```

`-c 60` starts 60 clients, and `-T 30` runs for 30 seconds. While it runs, count the database connections in a second terminal:

```bash
source ~/.supabase-learn.env
psql "$DB_URL" -c "select count(*) from pg_stat_activity where usename = 'postgres' and backend_type = 'client backend'"
```

You see about as many as the pool size, plus a few for your own tools, and not 60.

> Don't run this test with 60 clients on `DB_URL` or the direct connection. It would use every connection of a small project, and other clients would get errors.

## Step 4: Read the result

On our local test, with a pool size of 20:

| | Through the pooler | Direct |
|---|---|---|
| Clients | 60 | 60 |
| Database connections for these clients | 20 | 60 |
| Average time for a 50 ms query | 152 ms | 53 ms |
| Failed | 0 | 0 |

The pooler didn't make anything faster. Two thirds of the clients were waiting for a free connection at any moment. A pooler **protects the database** from too many connections, and works well when most clients are idle most of the time, as in real apps.

## Step 5: Choose a pool size

You find the setting under **Database > Settings**, in the connection pooling section. Supabase recommends:

- If you use the Data API a lot, at most 40% of the database connections
- If you don't, at most 80%

The pool size counts **for each database user**. Three apps with three users can open three times as many connections.

## Step 6: Find connections that do nothing useful

```sql
select pid, usename, application_name, state, now() - state_change as since
from pg_stat_activity
where backend_type = 'client backend' and state like 'idle in transaction%'
order by since desc;
```

A session that stays `idle in transaction` holds its locks, and keeps a pooled connection for itself. The usual cause is an app that forgot to commit.

Clean up:

```bash
rm sleep.sql
```

## What you learned

- Supabase's services and your apps share one connection limit.
- A pooler lets many clients share few connections. Clients wait when all are busy.
- The pool size counts for each database user.

## Exercise

An app has 40 serverless instances, and each opens a pool of 10 connections in session mode, on a Micro project. What happens, and which two settings would you change?

## Next steps

- Next tutorial: [Speed up queries with RLS](speed-up-rls-queries.md)
- All tutorials for this stage: [Stage 4: Connections and performance](README.md#stage-4-connections-and-performance)
- Learning path: [Supabase](../../../learning-paths/supabase.md#stage-4-connections-and-performance), stage 4

## Sources

- [Connection management](https://supabase.com/docs/guides/database/connection-management)
- [Connection pooling and limits](https://supabase.com/docs/guides/database/connecting-to-postgres/pooling-and-limits)
- [Compute and disk: limits](https://supabase.com/docs/guides/platform/compute-and-disk)
