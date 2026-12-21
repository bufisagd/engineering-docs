---
description: Find and safely end sessions that block others in PostgreSQL 18, and prevent a repeat.
owner: Claude
status: draft
level: intermediate
topics: [postgresql, locking, troubleshooting]
last_reviewed:
---

# Resolve blocking sessions in PostgreSQL

**Use case:** queries hang, the application times out, but CPU and disk are quiet. Sessions are probably waiting for a lock.

**Outcome:** you find the session at the head of the queue, end it safely, and reduce the chance of a repeat.

> **Status: draft.** Written for PostgreSQL 18. The diagnostic queries were tested on version 16. Validate on a test system before production use.

## Scope and prerequisites

- A superuser, or a role with `pg_read_all_stats` (to see all queries) and `pg_signal_backend` (to end sessions of non-superusers)
- Approval from the application owner before you end a session in production

## 1. Find who blocks whom

```sql
SELECT w.pid                       AS waiting_pid,
       now() - w.query_start       AS waiting_for,
       left(w.query, 60)           AS waiting_query,
       b.pid                       AS blocking_pid,
       b.usename                   AS blocking_user,
       b.state                     AS blocking_state,
       now() - b.xact_start        AS blocking_xact_age,
       left(b.query, 60)           AS blocking_query
FROM pg_stat_activity AS w
CROSS JOIN LATERAL unnest(pg_blocking_pids(w.pid)) AS x(pid)
JOIN pg_stat_activity AS b ON b.pid = x.pid
ORDER BY waiting_for DESC;
```

No rows means no session is currently waiting for a lock, so look for another cause.

For a session that is idle, `blocking_query` shows its **last** statement. The lock may come from an earlier statement in the same transaction.

## 2. Find the root blocker

A blocker can itself be waiting. This query returns only sessions that block others and are not blocked themselves:

```sql
SELECT pid, usename, application_name, client_addr, state,
       now() - xact_start AS xact_age, left(query, 80) AS last_query
FROM pg_stat_activity
WHERE pid IN (SELECT unnest(pg_blocking_pids(pid)) FROM pg_stat_activity)
  AND cardinality(pg_blocking_pids(pid)) = 0;
```

If `pg_blocking_pids` returns `0`, a prepared transaction holds the lock. Check `pg_prepared_xacts`.

## 3. Decide what to do

| Blocker | Action |
|---|---|
| `active`, making progress, nearly done | Wait |
| `active`, running a query that can be stopped | Cancel the query |
| `idle in transaction` | Terminate the session. Cancelling does nothing, because no query is running. |
| A schema change that is waiting, with a queue behind it | Cancel the schema change, then retry with a `lock_timeout` (step 6) |
| A prepared transaction | Ask the owner, then use `COMMIT PREPARED` or `ROLLBACK PREPARED` |

## 4. End the blocker

> **Warning:** ending a session rolls back its open transaction, and the uncommitted work is lost. Confirm the PID and get approval first.

Replace `12345` with the PID from step 2. Try the gentler option first:

```sql
SELECT pg_cancel_backend(12345);     -- stops the current query only
SELECT pg_terminate_backend(12345);  -- ends the whole session
```

Never use `kill -9` on a backend. PostgreSQL would then disconnect every session and run crash recovery.

## 5. Validate

Run the query from step 1 again. It should return no rows, or only short waits. Confirm that the application has recovered.

## 6. Prevent a repeat

**End abandoned transactions.** This example applies to one application role, for new sessions:

```sql
ALTER ROLE app_user SET idle_in_transaction_session_timeout = '5min';
```

Check with the application owner first, because affected sessions are disconnected.

**Protect schema changes.** A waiting `ALTER TABLE` makes later queries on the same table wait behind it. Make it give up quickly instead:

```sql
SET lock_timeout = '3s';
ALTER TABLE orders ADD COLUMN note text;
```

If it times out, retry later.

**Log long lock waits.** This logs any wait longer than `deadlock_timeout` (1 second by default):

```sql
ALTER SYSTEM SET log_lock_waits = on;
SELECT pg_reload_conf();
```

## Risks and recovery notes

- Uncommitted work of an ended session is lost, and the application may need to retry.
- Rolling back a large transaction is quick in PostgreSQL, but it leaves dead tuples behind. Vacuum cleans these up later.
- If the same blocker keeps coming back, the cause is in the application. Ending sessions only treats the symptom.

## Related

- [Row versions and vacuum](../../explanations/postgresql/mvcc-and-vacuum.md)
- [Transaction and lock terms](../../references/postgresql/operations-reference.md#transactions-and-locks)
- [Official documentation: explicit locking](https://www.postgresql.org/docs/18/explicit-locking.html)
