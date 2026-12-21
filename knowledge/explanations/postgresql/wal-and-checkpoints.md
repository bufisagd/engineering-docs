---
description: How the write-ahead log and checkpoints in PostgreSQL 18 protect data and make replication possible.
owner: Claude
status: draft
level: intermediate
topics: [postgresql, architecture, wal]
last_reviewed:
---

# The write-ahead log and checkpoints in PostgreSQL

The write-ahead log (WAL) is how PostgreSQL keeps your data safe without making every commit slow. It follows one rule: **a change must be in the log on disk before the changed data may be written to its data file.**

> **Status: draft.** Based on the official PostgreSQL 18 documentation. Not yet reviewed by a second person.

**Read first:** [PostgreSQL architecture: an overview](architecture.md)

## What a commit waits for

One transaction may change pages in many different files. Writing them all at commit would be slow. Adding records to the end of one log is much faster.

So at commit, PostgreSQL writes only the log to disk. The changed pages stay in memory and are written later. After a crash, PostgreSQL replays the log to restore the changes that had not reached the data files.

## What a checkpoint does

Without checkpoints, recovery would have to replay the log from the very beginning. A **checkpoint** writes all changed pages to the data files and notes the position in the log. Recovery then starts from there.

A checkpoint starts when one of these happens:

- `checkpoint_timeout` has passed (default: 5 minutes)
- The log is growing towards `max_wal_size` (default: 1 GB)

How often should they run? It is a trade-off:

| | Often | Rarely |
|---|---|---|
| Recovery after a crash | Faster | Slower |
| Disk space for the log | Less | More |
| Writing during normal work | More | Less |

Frequent checkpoints cause more writing because of **full-page writes**: the first change to a page after a checkpoint copies the whole page to the log. This protects against pages that were only half-written when the server crashed.

## What else the log is used for

- **Streaming replication:** a second server, called a standby, replays the log all the time.
- **Point-in-time recovery:** a backup plus the saved log lets you return to a chosen moment.
- **Logical replication:** the log is translated into row changes and sent to another database.

A **replication slot** keeps the log until its **consumer**, such as a standby, has received it. If the consumer never returns, the log grows until the disk is full.

## Trading safety for speed

With `synchronous_commit = off`, a commit doesn't wait for the log to reach the disk. A crash may then lose the most recent transactions, but it doesn't corrupt the database.

## Common misunderstandings

- **"A commit writes my row to the table file."** It writes the log. The table file comes later.
- **"`pg_wal` holds log files, so I can delete them."** They are needed for recovery. Deleting them can destroy the database.
- **"A standby is a backup."** It also replays mistakes, such as an accidental `DROP TABLE`.

## Related

- Apply it: [Diagnose WAL growth](../../how-to/postgresql/diagnose-wal-growth.md)
- Look up settings: [Operations reference](../../references/postgresql/operations-reference.md)
- Go further: [Set up a streaming replication standby](../../how-to/postgresql/set-up-streaming-standby.md)

## Sources

- [Reliability and the write-ahead log](https://www.postgresql.org/docs/18/wal.html)
- [WAL configuration](https://www.postgresql.org/docs/18/wal-configuration.html)
