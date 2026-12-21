---
description: Compare the direct connection, session mode, and transaction mode in Supabase, and see how a session setting leaks to another client in transaction mode.
owner: Claude
status: draft
level: intermediate
topics: [supabase, postgresql, configuration]
last_reviewed:
---

# Choose a connection type

Supabase offers several addresses for the same database. Choosing the wrong one causes errors that look random. In this tutorial you try them, and see for yourself what transaction mode breaks.

> **Status: draft.** Checked in December 2026 on a local Supabase (CLI 3.7.0, PostgreSQL 17.12): steps 2 and 3, with the local pooler. Hosted addresses and limits come from the Supabase documentation.

## What you will have at the end

- Connection strings for session mode and transaction mode
- A demonstration of a setting that leaks from one client to another
- A rule for which connection to use where

Allow about 35 minutes.

## Prerequisites

- A hosted project, and the file `~/.supabase-learn.env` from stage 1

No cost.

## The connection types

| Type | Host and port | User | Network |
|---|---|---|---|
| Direct | `db.<project-ref>.supabase.co:5432` | `postgres` | IPv6, or IPv4 with a paid add-on |
| Session mode | `<pooler-host>:5432` | `postgres.<project-ref>` | IPv4 |
| Transaction mode | `<pooler-host>:6543` | `postgres.<project-ref>` | IPv4 |

A **pooler** keeps a small number of database connections and shares them among many clients. The shared pooler on Supabase is called Supavisor. Paid plans also have a dedicated pooler (PgBouncer) next to the database.

- In **session mode**, a client keeps one database connection until it disconnects.
- In **transaction mode**, a client gets a connection only for one transaction. The next transaction may use another one.

## Step 1: Add the transaction string

`DB_URL` uses session mode, on port 5432. In `~/.supabase-learn.env`, add the same string with port 6543. You also find it under **Connect > Transaction pooler**:

```bash
export TX_URL='postgresql://postgres.<project-ref>:<password>@<pooler-host>:6543/postgres?sslmode=require'
```

```bash
source ~/.supabase-learn.env
psql "$DB_URL" -c "select 'session mode works'"
psql "$TX_URL" -c "select 'transaction mode works'"
```

Try the direct connection too. If your network has no IPv6, it fails, and that is a common first problem with Supabase:

```bash
psql 'postgresql://postgres@db.<project-ref>.supabase.co:5432/postgres?sslmode=require' -c "select 'direct works'"
```

## Step 2: Watch a setting leak

In transaction mode, change a setting the usual way, for the session:

```bash
psql "$TX_URL" -c "set statement_timeout = '7s'"
```

Now act as other clients, which never changed anything:

```bash
for i in 1 2 3 4 5 6 7 8; do
  psql "$TX_URL" -At -c "select pg_backend_pid(), current_setting('statement_timeout')"
done
```

One or more lines show `7s`. The first number is the database process that answered. The setting stayed on that process, and whoever gets the process next inherits it. Meanwhile, the client that made the change may get a different process, and lose it.

## Step 3: Use a setting safely

`set local` lasts only until the end of the transaction:

```bash
psql "$TX_URL" -At -c "begin" -c "set local work_mem = '9MB'" -c "show work_mem" -c "commit" -c "show work_mem"
```

Inside the transaction you see `9MB`, and after it the normal value.

Clear the setting from step 2. Run this until the check from step 2 shows the normal value everywhere:

```bash
psql "$TX_URL" -c "reset statement_timeout"
```

## Step 4: Know what else breaks

These depend on the session, so don't use them in transaction mode:

- `set` without `local`, and temporary tables
- Session-level advisory locks, and `listen`
- Prepared statements, on the shared pooler. A typical error is `prepared statement "..." already exists`.

Many libraries use prepared statements without telling you. Turn them off for transaction mode, for example with `prepare: false` in Postgres.js, `prepareThreshold=0` in JDBC, or `statement_cache_size=0` in asyncpg.

## Step 5: Choose

| Client | Use |
|---|---|
| Web page or mobile app | The Data API, never a database connection |
| Web server that runs all the time | Direct, or session mode without IPv6 |
| Serverless function | Transaction mode |
| `pg_dump`, migrations, replication | Direct. Session mode works for `pg_dump` and migrations without IPv6. |

## What you learned

- Port 5432 on the pooler is session mode, and 6543 is transaction mode.
- In transaction mode, nothing may depend on the session. Use `set local`.
- The direct connection needs IPv6, unless you pay for IPv4.

## Exercise

A team reports that a report job fails about once in ten runs, with `relation "tmp_totals" does not exist`. The job creates a temporary table and uses port 6543. Explain the problem, and give two solutions.

## Next steps

- Next tutorial: [Watch the connection limits](watch-connection-limits.md)
- All tutorials for this stage: [Stage 4: Connections and performance](README.md#stage-4-connections-and-performance)
- Learning path: [Supabase](../../../learning-paths/supabase.md#stage-4-connections-and-performance), stage 4

## Sources

- [Connect to your database](https://supabase.com/docs/guides/database/connecting-to-postgres)
- [Connection pooling and limits](https://supabase.com/docs/guides/database/connecting-to-postgres/pooling-and-limits)
