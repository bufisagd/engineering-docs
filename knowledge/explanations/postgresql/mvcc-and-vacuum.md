---
description: Why PostgreSQL 18 keeps several versions of a row, and how vacuum cleans them up.
owner: Claude
status: draft
level: intermediate
topics: [postgresql, architecture, vacuum]
last_reviewed:
---

# Row versions and vacuum in PostgreSQL

PostgreSQL doesn't overwrite a row when you update it. It writes a new version, so that people reading the old one aren't disturbed. This is called **multiversion concurrency control (MVCC)**. The price is that old versions must be cleaned up, which is the job of **vacuum**.

> **Status: draft.** Based on the official PostgreSQL 18 documentation. Not yet reviewed by a second person.

**Read first:** [PostgreSQL architecture: an overview](architecture.md)

## How an update works

Each row version, or **tuple**, records two transactions:

- `xmin`: the one that created it
- `xmax`: the one that deleted or replaced it (0 if none)

Suppose transaction 733 changes an amount from 1.99 to 2.99:

| Version | `xmin` | `xmax` | `amount` |
|---|---|---|---|
| Old | 732 | 733 | 1.99 |
| New | 733 | 0 | 2.99 |

Both versions now exist in the table.

## Who sees which version

Each query uses a **snapshot**: a record of which transactions had finished when it was taken. A snapshot from before 733 committed sees 1.99. A later one sees 2.99. Neither waits for the other.

Two sessions that change the **same row** do wait for each other.

## Why vacuum is needed

When no snapshot can see the old version any more, it is a **dead tuple**. Vacuum makes its space available for new rows. **Autovacuum** does this automatically, after enough rows have changed.

Vacuum usually doesn't make the file smaller. A table that is much larger than its data needs is called **bloated**.

## Old transactions stop the cleanup

Vacuum must keep every version that some open snapshot might still need. So **one transaction left open for hours can cause bloat in many tables**, even tables it never used.

A typical cause is an application that starts a transaction and forgets to finish it. Such a session appears as `idle in transaction`.

## Common misunderstandings

- **"`DELETE` frees disk space."** It only creates dead tuples. Vacuum then makes the space reusable inside the table.
- **"Autovacuum causes load, so turn it off."** The work then piles up and becomes bigger. Tune it instead.

## Related

- Apply it: [Control table bloat](../../how-to/postgresql/control-table-bloat.md) and [Check routine maintenance](../../how-to/postgresql/check-routine-maintenance.md)
- See it yourself: [Explore a running PostgreSQL server](../../tutorials/postgresql/explore-running-server.md)
- See also: [Transactions and isolation](transactions-and-isolation.md)
- Go deeper: [Storage internals](storage-internals.md)

## Sources

- [Concurrency control](https://www.postgresql.org/docs/18/mvcc.html)
- [Routine vacuuming](https://www.postgresql.org/docs/18/routine-vacuuming.html)
