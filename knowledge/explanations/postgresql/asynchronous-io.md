---
description: What asynchronous I/O in PostgreSQL 18 does, which workloads benefit, and how to choose an I/O method.
owner: Claude
status: draft
level: advanced
topics: [postgresql, architecture, performance]
last_reviewed:
---

# Asynchronous I/O in PostgreSQL

Version 18 can request several pages from storage at once, instead of waiting for each one. This is called **asynchronous I/O (AIO)**, and it is on by default.

> **Status: draft.** Based on the official PostgreSQL 18 documentation. Not yet reviewed by a second person.

**Read first:** [Processes and memory](processes-and-memory.md)

## The problem it solves

Suppose a query needs 1,000 reads from a cloud volume, and each takes 1 ms. One after another, they take a full second, during which the backend mostly waits. With 16 in progress at a time, the waiting could ideally drop to about 63 ms.

Earlier versions could only hint to the operating system which pages would be needed soon. Now PostgreSQL manages the reads itself.

## What benefits

| Helps | Does not help |
|---|---|
| Sequential scans of large tables | Data already in shared buffers |
| Bitmap heap scans | Lookups of a single row |
| Vacuum | Writing data pages or WAL |

In version 18, AIO covers **reads only**. The slower the storage responds, the larger the possible gain.

## Choosing an I/O method

`io_method` decides who carries out the reads. Changing it needs a restart.

| Value | How it works | When to consider it |
|---|---|---|
| `worker` (default) | Separate I/O worker processes do the reads | The best starting point |
| `io_uring` | The Linux kernel does them | When tests show a gain, and both your kernel and your PostgreSQL build support it |
| `sync` | The backend does each read itself | To compare, or to rule out AIO as the cause of a problem |

Two other settings matter most:

- `io_workers` (default 3): the number of worker processes. Busy servers with fast storage may need more.
- `effective_io_concurrency` (default 16): how many reads one session tries to keep in progress.

Higher values aren't always better. Too many reads at once increase the response time for everyone.

## Seeing it at work

- `pg_aios` lists the I/O operations in progress right now.
- `pg_stat_io` shows totals for each type of process. Turn on `track_io_timing` to include timings.

Reads done by I/O workers belong to those processes, not to the backend. Keep this in mind when you use operating system tools to find which session is reading from disk.

## Related

- Look up settings: [Internals reference](../../references/postgresql/internals-reference.md)

## Sources

- [I/O settings](https://www.postgresql.org/docs/18/runtime-config-resource.html#RUNTIME-CONFIG-RESOURCE-IO)
- [The `pg_aios` view](https://www.postgresql.org/docs/18/view-pg-aios.html)
- [PostgreSQL 18 release notes](https://www.postgresql.org/docs/18/release-18.html)
