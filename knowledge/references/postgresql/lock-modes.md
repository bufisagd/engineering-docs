---
description: Table and row lock modes in PostgreSQL 18, which statements take them, and which ones conflict.
owner: Claude
status: draft
level: intermediate
topics: [postgresql, locking]
last_reviewed:
---

# Lock modes

**Scope:** table and row locks in PostgreSQL 18. For the ideas, see [Locks](../../explanations/postgresql/locks.md). For timeouts and isolation levels, see the [operations reference](operations-reference.md#transactions-and-locks).

> **Status: draft.** The modes of the most used statements were tested on PostgreSQL 18.7. The rest is from the official documentation.

## What a statement blocks

| Statement | Mode | Reads | Writes |
|---|---|---|---|
| `SELECT` | `ACCESS SHARE` | Go on | Go on |
| `SELECT ... FOR UPDATE` | `ROW SHARE` | Go on | Go on, except on these rows |
| `INSERT`, `UPDATE`, `DELETE`, `MERGE` | `ROW EXCLUSIVE` | Go on | Go on, except on these rows |
| `VACUUM`, `ANALYZE`, `CREATE INDEX CONCURRENTLY`, `REINDEX CONCURRENTLY`, `ALTER TABLE ... VALIDATE CONSTRAINT`, `ALTER TABLE ... SET (autovacuum_...)` | `SHARE UPDATE EXCLUSIVE` | Go on | Go on |
| `CREATE INDEX` | `SHARE` | Go on | **Wait** |
| `REINDEX` | `SHARE`, and `ACCESS EXCLUSIVE` on the index | Usually **wait** | **Wait** |
| `CREATE TRIGGER`, `ALTER TABLE ... ADD FOREIGN KEY` (on both tables) | `SHARE ROW EXCLUSIVE` | Go on | **Wait** |
| `REFRESH MATERIALIZED VIEW CONCURRENTLY` | `EXCLUSIVE` | Go on | **Wait** |
| `DROP TABLE`, `TRUNCATE`, `VACUUM FULL`, `REFRESH MATERIALIZED VIEW`, most forms of `ALTER TABLE`, `LOCK TABLE` | `ACCESS EXCLUSIVE` | **Wait** | **Wait** |

A statement that waits also blocks later ones that conflict with it, even if they don't conflict with the current holder.

## Conflicts between table locks

**X** means that the second session waits.

| | AS | RS | RE | SUE | S | SRE | E | AE |
|---|---|---|---|---|---|---|---|---|
| `ACCESS SHARE` (AS) | | | | | | | | X |
| `ROW SHARE` (RS) | | | | | | | X | X |
| `ROW EXCLUSIVE` (RE) | | | | | X | X | X | X |
| `SHARE UPDATE EXCLUSIVE` (SUE) | | | | X | X | X | X | X |
| `SHARE` (S) | | | X | X | | X | X | X |
| `SHARE ROW EXCLUSIVE` (SRE) | | | X | X | X | X | X | X |
| `EXCLUSIVE` (E) | | X | X | X | X | X | X | X |
| `ACCESS EXCLUSIVE` (AE) | X | X | X | X | X | X | X | X |

The names are historical. `ROW SHARE` and `ROW EXCLUSIVE` are **table** locks too.

## Conflicts between row locks

| Taken by | Mode | Waits for |
|---|---|---|
| Foreign key check, on the parent row | `FOR KEY SHARE` | `FOR UPDATE` |
| `SELECT ... FOR SHARE` | `FOR SHARE` | `FOR NO KEY UPDATE`, `FOR UPDATE` |
| `UPDATE` that changes no key column | `FOR NO KEY UPDATE` | All except `FOR KEY SHARE` |
| `DELETE`, `UPDATE` of a key column, `SELECT ... FOR UPDATE` | `FOR UPDATE` | All |

| Option of `SELECT ... FOR UPDATE` | If the row is locked |
|---|---|
| None | Wait |
| `NOWAIT` | Error at once |
| `SKIP LOCKED` | Leave the row out. For job queues. |

## Safer forms of schema changes

| Instead of | Use |
|---|---|
| `CREATE INDEX` | `CREATE INDEX CONCURRENTLY` |
| `REINDEX` | `REINDEX ... CONCURRENTLY` |
| `ADD CONSTRAINT ... CHECK` or `FOREIGN KEY` | `ADD CONSTRAINT ... NOT VALID`, then `VALIDATE CONSTRAINT` |
| `ALTER TABLE` without a limit | `SET lock_timeout` first, and repeat if it fails |

## Sources

- [Explicit locking](https://www.postgresql.org/docs/18/explicit-locking.html)
- [ALTER TABLE](https://www.postgresql.org/docs/18/sql-altertable.html), [SELECT: the locking clause](https://www.postgresql.org/docs/18/sql-select.html#SQL-FOR-UPDATE-SHARE)
