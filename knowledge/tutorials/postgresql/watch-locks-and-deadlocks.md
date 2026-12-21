---
description: Create a blocked update, a queue behind a schema change, and a deadlock on a practice PostgreSQL 18 server, and find the cause of each.
owner: Claude
status: draft
level: intermediate
topics: [postgresql, locking]
last_reviewed:
---

# Watch locks and deadlocks

In this tutorial you cause three typical lock problems on purpose. Once you have seen them in a quiet moment, you recognize them in a stressful one.

> **Status: draft.** The SQL was tested in December 2026 on PostgreSQL 18.7 on Ubuntu. Not yet run on RHEL. Use a disposable machine, not a production server.

Allow about 35 minutes.

## What you will have at the end

- A blocked session that you found with one query
- A small schema change that stops all readers, and the setting that prevents it
- A deadlock, and the way out of it

## Prerequisites

- The server and the `shop` database from [stage 1](README.md#stage-1-linux-and-installation)
- Four terminals. Call them **A**, **B**, **C**, and **Watch**, and connect in each:

```bash
psql -h localhost -U shop_user -d shop
```

In Watch, save a query under a short name. You use it in every step:

```sql
\set w 'SELECT pid, state, wait_event_type AS waits_for, pg_blocking_pids(pid) AS blocked_by, left(query, 40) AS query FROM pg_stat_activity WHERE datname = current_database() AND pid <> pg_backend_pid() ORDER BY pid;'
```

## Step 1: Block a row

In A, change a row, and "forget" to commit:

```sql
BEGIN;
UPDATE orders SET amount = 1 WHERE order_id = 1;
```

In B, read the row, then change it:

```sql
SELECT amount FROM orders WHERE order_id = 1;
UPDATE orders SET amount = 2 WHERE order_id = 1;
```

The `SELECT` answers at once, with the old value. The `UPDATE` hangs. In Watch, type `:w` and press Enter:

```text
  pid  |        state        | waits_for | blocked_by |                  query
-------+---------------------+-----------+------------+------------------------------------------
 41895 | idle in transaction | Client    | {}         | UPDATE orders SET amount = 1 WHERE order
 41911 | active              | Lock      | {41895}    | UPDATE orders SET amount = 2 WHERE order
```

Read it like this: 41911 waits for a **lock**, and 41895 holds it. That session is `idle in transaction`. It does nothing, and still blocks.

Type `ROLLBACK;` in A. B continues immediately.

## Step 2: Stop everyone with a small change

In A, start a "long report" and leave the transaction open:

```sql
BEGIN;
SELECT count(*) FROM orders;
```

In B, add a column:

```sql
ALTER TABLE orders ADD COLUMN note text;
```

In C, do a simple read:

```sql
SELECT count(*) FROM orders;
```

Now B **and** C hang, although A and C only read. Type `:w` in Watch. C is blocked by B, and B by A. This is the lock queue: C has to stand behind the waiting `ALTER TABLE`.

On a real system, C is every user of your application. Press Ctrl+C in B, and C answers at once.

## Step 3: Let the change give up

In B, try again with a limit:

```sql
SET lock_timeout = '2s';
ALTER TABLE orders ADD COLUMN note text;
```

```text
ERROR:  canceling statement due to lock timeout
```

Nothing changed, and nobody waited for longer than two seconds. Type `COMMIT;` in A, and run the `ALTER TABLE` in B again. Now it works immediately. Remove the column again:

```sql
ALTER TABLE orders DROP COLUMN note;
RESET lock_timeout;
```

## Step 4: Create a deadlock

In A:

```sql
BEGIN;
UPDATE orders SET amount = 1 WHERE order_id = 1;
```

In B:

```sql
BEGIN;
UPDATE orders SET amount = 1 WHERE order_id = 2;
```

In A, which now waits for B:

```sql
UPDATE orders SET amount = 1 WHERE order_id = 2;
```

In B, which now waits for A:

```sql
UPDATE orders SET amount = 1 WHERE order_id = 1;
```

After about one second, one of the two gets this, and the other continues:

```text
ERROR:  deadlock detected
DETAIL:  Process 41828 waits for ShareLock on transaction 1142; blocked by process 41832.
Process 41832 waits for ShareLock on transaction 1141; blocked by process 41828.
```

Type `ROLLBACK;` in both. If both had started with order 1, there would have been a short wait, and no deadlock.

## What you learned

- Readers don't wait for changed rows. Writers of the same row do.
- Locks end with the transaction, not with the statement.
- A waiting schema change blocks everyone behind it. `lock_timeout` prevents that.
- PostgreSQL solves a deadlock itself, but not a forgotten transaction.

## Exercise

Repeat step 1. This time, don't touch A. Use [Resolve blocking sessions](../../how-to/postgresql/resolve-blocking-sessions.md) to find and end the blocker from Watch. You may end it because it belongs to the same role. What does A say when you type the next command?

## Next steps

- Next tutorial: [Maintain tables](maintain-tables.md)
- Understand it: [Locks](../../explanations/postgresql/locks.md)
- Look up a mode: [Lock modes](../../references/postgresql/lock-modes.md)
- All tutorials for this stage: [Stage 3: How PostgreSQL works](README.md#stage-3-how-postgresql-works)
- Learning path: [PostgreSQL DBA](../../../learning-paths/postgresql-dba.md#stage-3-how-postgresql-works), stage 3

## Sources

- [Explicit locking](https://www.postgresql.org/docs/18/explicit-locking.html)
- [Viewing locks](https://www.postgresql.org/docs/18/monitoring-locks.html)
