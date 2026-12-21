---
description: Why sessions wait for each other in PostgreSQL 18: row locks, table locks, the lock queue, and deadlocks.
owner: Claude
status: draft
level: intermediate
topics: [postgresql, locking]
last_reviewed:
---

# Locks in PostgreSQL

A **lock** is a reservation. It makes a second session wait, so that two changes can't damage each other. Locks are normal, and usually last for milliseconds. They become a problem when someone holds one for too long.

> **Status: draft.** The behavior was checked on PostgreSQL 18.7. Not yet reviewed by a second person.

## Two kinds that matter

| | Row lock | Table lock |
|---|---|---|
| Taken by | `UPDATE`, `DELETE`, `SELECT ... FOR UPDATE` | **Every** statement that uses the table, even `SELECT` |
| Blocks | Others who want to change the same row | Depends on the mode |
| Usual trouble | A forgotten transaction | A schema change at a busy time |

Reading never waits for a row lock, because the reader simply sees the older version.

Table locks come in eight **modes**, from very weak to very strong. Two sessions wait only if their modes conflict. `SELECT` takes the weakest, and `DROP TABLE` the strongest. That is why you can't drop a table that someone is reading.

**All locks are held until the transaction ends**, not until the statement ends. This is the most important sentence on this page. It explains why a session that does nothing at all, but forgot to commit, can stop others.

## The queue: how a fast change stops everything

Adding a column takes a few milliseconds. Yet it can bring down an application:

```mermaid
flowchart LR
    A["1. A report reads the table for 20 minutes"] --> B["2. ALTER TABLE waits for the report"]
    B --> C["3. Every new SELECT waits behind ALTER TABLE"]
```

The new queries don't conflict with the report. They conflict with the `ALTER TABLE` that is **waiting** in front of them. PostgreSQL works like this on purpose, or the change would never get its turn.

The lesson: set `lock_timeout` before a schema change. It is better that the change gives up after a few seconds than that everyone waits.

## Deadlocks

Ana's transaction locked row 1 and wants row 2. Budi's locked row 2 and wants row 1. Both would wait forever. After one second (`deadlock_timeout`), PostgreSQL looks for such a circle and cancels one of them with `deadlock detected`. The other continues.

So a deadlock solves itself, unlike a long wait. The cancelled transaction must be repeated. To prevent it, let all programs change rows **in the same order**, for example by ID, and keep transactions short.

## Waiting, or slow?

They look the same to the user, but need opposite answers:

| | Waiting for a lock | Slow |
|---|---|---|
| CPU and disk | Quiet | Busy |
| `wait_event_type` in `pg_stat_activity` | `Lock` | Something else, or empty |
| Fix | Find the session that blocks | Improve the query |

More memory or CPU never helps against locks.

## Common misunderstandings

- **"The session is idle, so it can't block anyone."** `idle in transaction` holds its locks.
- **"The last query of the blocker took the lock."** It can have been any earlier statement of the same transaction.
- **"`CREATE INDEX` only reads, so it is safe."** It blocks all writes until it finishes. `CREATE INDEX CONCURRENTLY` doesn't.

## Related

- Try it: [Watch locks and deadlocks](../../tutorials/postgresql/watch-locks-and-deadlocks.md)
- Fix it: [Resolve blocking sessions](../../how-to/postgresql/resolve-blocking-sessions.md)
- Look it up: [Lock modes](../../references/postgresql/lock-modes.md)

## Sources

- [Explicit locking](https://www.postgresql.org/docs/18/explicit-locking.html)
- [Lock management settings](https://www.postgresql.org/docs/18/runtime-config-locks.html)
