---
description: How PostgreSQL 18 lays out tables on disk, and how this affects updates, large values, and transaction ID wraparound.
owner: Claude
status: draft
level: advanced
topics: [postgresql, architecture, storage, vacuum]
last_reviewed:
---

# Storage internals of PostgreSQL

A table is a file made of 8 kB pages. How PostgreSQL arranges rows in those pages explains several things you may notice in production: why one extra index slows down updates, why large values behave differently, and why old tables still need vacuuming.

> **Status: draft.** Based on the official PostgreSQL 18 documentation. Not yet reviewed by a second person.

**Read first:** [Row versions and vacuum](mvcc-and-vacuum.md)

## Inside a page

Each table or index is stored in files of up to 1 GB. A heap (table) page looks like this:

```text
+-------------------------------+
| Header (24 bytes)             |
| Line pointers 1, 2, 3 ... --> |
|                               |
|          free space           |
|                               |
| <-- ... tuple 3, 2, 1         |
+-------------------------------+
```

A tuple's address, its `ctid`, is the page number and the line pointer number. Index entries lead to this address.

Version 18 enables **data checksums** by default in new clusters. They detect pages damaged by storage, but can't repair them. `pg_upgrade` requires the same checksum setting in both clusters.

## Companion files

| File | Records | Used for |
|---|---|---|
| Free space map (`_fsm`) | How much room each page has | Placing new tuples |
| Visibility map (`_vm`) | Pages where every tuple is visible to everyone, or frozen | Letting vacuum skip pages, and index-only scans skip the table |

An index-only scan becomes slower when the visibility map is out of date. The solution is more frequent vacuuming.

## Large values: TOAST

A row must fit in one page. When it exceeds about 2 kB, PostgreSQL compresses its large values or moves them to a separate TOAST table. Queries that don't select these columns avoid reading them, which is one reason to avoid `SELECT *`.

## Updates that skip the indexes: HOT

Normally, a new row version needs a new entry in every index. A **heap-only tuple (HOT)** update avoids this if:

- no indexed column changes (summarizing indexes, such as BRIN, are an exception), and
- the new version fits in the same page.

So an index on a column that changes often has a hidden cost. It can disable HOT for those updates, and then every index on the table gets a new entry. A lower `fillfactor` leaves room in each page and makes HOT more likely.

## Freezing and transaction ID wraparound

Transaction IDs have 32 bits, so they are eventually reused. A row created long ago could then appear to come from the future. To prevent this, vacuum **freezes** old tuples, which marks them as visible to everyone.

Autovacuum forces this once a table's age passes `autovacuum_freeze_max_age` (200 million transactions by default), even if autovacuum is disabled. If freezing still can't keep up, PostgreSQL eventually refuses commands that need a new transaction ID. Reads continue to work.

In version 18, normal vacuums also freeze some pages early. This spreads out work that used to arrive all at once.

## Trade-offs

| Choice | Benefit | Cost |
|---|---|---|
| Lower `fillfactor` | More HOT updates | A larger table |
| More indexes | Faster lookups | Slower writes, fewer HOT updates |
| Checksums | Corruption is detected | Some CPU time and extra WAL |

## Related

- Apply it: [Tune autovacuum](../../how-to/postgresql/tune-autovacuum.md) and [Reclaim table space](../../how-to/postgresql/reclaim-table-space.md)
- Look up terms: [Internals reference](../../references/postgresql/internals-reference.md)

## Sources

- [Database physical storage](https://www.postgresql.org/docs/18/storage.html)
- [Heap-only tuples](https://www.postgresql.org/docs/18/storage-hot.html)
- [Preventing wraparound failures](https://www.postgresql.org/docs/18/routine-vacuuming.html#VACUUM-FOR-WRAPAROUND)
