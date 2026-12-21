---
description: Terms, files, processes, and settings for the storage, transaction, and I/O internals of PostgreSQL 18.
owner: Claude
status: draft
level: advanced
topics: [postgresql, architecture, storage, configuration]
last_reviewed:
---

# Internals reference

**Scope:** PostgreSQL 18. Defaults are from the official documentation; your packages or configuration may differ. **[18]** marks what is new or changed in version 18.

> **Status: draft.** Based on the official PostgreSQL 18 documentation. Not yet reviewed by a second person.

See also: [Essential terms](terms.md) (beginner) · [Operations reference](operations-reference.md) (intermediate)

**Contents:** [Storage](#storage) · [Data directory](#data-directory) · [Transaction IDs](#transaction-ids) · [WAL internals](#wal-internals) · [Processes](#processes) · [Asynchronous I/O](#asynchronous-io)

## Storage

| Term | Definition |
|---|---|
| Relation | A table, index, view, or similar object listed in `pg_class`. |
| OID | The numeric identifier of a database object. |
| Page (block) | The unit of storage. 8 kB unless changed at build time. |
| Heap | The main storage of a table. Rows are in no particular order. |
| Tuple | One physical version of a row. |
| Line pointer | An entry in a page that points to a tuple. |
| `ctid` | A tuple's location: `(page, line pointer)`. Changes when the row is updated. |
| Filenode | The number used as a relation's file name. Can change, for example after `TRUNCATE` or `REINDEX`. |
| Fork | One of a relation's files: main, `_fsm`, `_vm`, or `_init`. |
| Free space map | Records the free space in each page (`_fsm`). |
| Visibility map | Records which pages are all-visible and all-frozen (`_vm`). |
| TOAST | Compression or separate storage of large values, considered when a row exceeds about 2 kB. A value can be at most 1 GB. |
| HOT update | An update that needs no new index entries. |
| `fillfactor` | How full to pack pages. Default: 100% for tables, 90% for B-tree indexes. |
| Data checksums **[18]** | Detect damaged pages. On by default for new clusters since 18. |
| Tablespace | A directory outside the default location where relations can be stored. |

## Data directory

| Entry | Contents |
|---|---|
| `base/` | One subdirectory per database |
| `global/` | Cluster-wide tables, such as `pg_database` |
| `pg_wal/` | WAL segments. **Never delete files here by hand.** |
| `pg_xact/` | Commit status of transactions. **Never delete files here.** |
| `pg_replslot/` | Replication slot data |
| `pg_tblspc/` | Symbolic links to tablespaces |
| `postgresql.auto.conf` | Settings from `ALTER SYSTEM`. Overrides `postgresql.conf`. |
| `postmaster.pid` | Lock file of the running server |

`SELECT pg_relation_filepath('orders');` returns the path of a table's first file.

## Transaction IDs

| Term | Definition |
|---|---|
| XID | A 32-bit number given to a transaction that writes. |
| `xmin` | The XID that created a tuple. |
| `xmax` | The XID that deleted, replaced, or locked a tuple. 0 if none. |
| xmin horizon | The oldest XID that may still matter to a snapshot. Vacuum can't remove tuples that died after it. |
| Freezing | Marks old tuples as visible to everyone, so that XIDs can be reused. |
| Wraparound | Running out of usable XIDs because old tuples were not frozen. PostgreSQL then refuses commands that need a new XID. |

| Setting | Meaning | Default | Change requires |
|---|---|---|---|
| `autovacuum_freeze_max_age` | XID age that forces a vacuum | 200 million | Restart |
| `autovacuum_worker_slots` **[18]** | Upper limit for `autovacuum_max_workers` | 16 | Restart |
| `vacuum_max_eager_freeze_failure_rate` **[18]** | How far normal vacuums try to freeze pages early. 0 turns this off. | 0.03 | Session |

## WAL internals

| Term | Definition |
|---|---|
| LSN | Log sequence number: a byte position in the WAL, such as `0/16B3748`. |
| Full-page write | A copy of the whole page in WAL, at its first change after a checkpoint. |
| Timeline | A branch of WAL history, created by a promotion or point-in-time recovery. |

| Setting | Meaning | Default | Change requires |
|---|---|---|---|
| `wal_buffers` | Shared memory for WAL not yet written | -1: 1/32 of `shared_buffers`, at most one segment | Restart |
| `full_page_writes` | Protects against half-written pages | `on` | Reload |
| `checkpoint_completion_target` | Fraction of the interval over which a checkpoint is spread | 0.9 | Reload |
| `huge_pages` | Whether to request huge pages for shared memory | `try` | Restart |

## Processes

These are in addition to the ones in [Processes and memory](../../explanations/postgresql/processes-and-memory.md#background-processes).

| Process | Runs when |
|---|---|
| Startup process | During crash recovery, and on a standby. Replays WAL. |
| WAL sender | A standby, subscriber, or backup client is connected |
| WAL receiver | The server is a streaming standby |
| Archiver | `archive_mode` is enabled |
| WAL summarizer | `summarize_wal = on`. Needed for incremental backups. |
| Parallel worker | A query uses a parallel plan |
| Logger | `logging_collector = on` |

## Asynchronous I/O

| Setting or view | Meaning | Default | Change requires |
|---|---|---|---|
| `io_method` **[18]** | `worker`, `io_uring`, or `sync` | `worker` | Restart |
| `io_workers` **[18]** | Number of I/O workers, if `io_method = worker` | 3 | Reload |
| `io_max_concurrency` **[18]** | Maximum concurrent operations per process | -1 (automatic, at most 64) | Restart |
| `effective_io_concurrency` **[18]** | Concurrent I/O a session tries to start. Was 1 before 18. | 16 | Session |
| `maintenance_io_concurrency` **[18]** | The same for maintenance work. Was 10 before 18. | 16 | Session |
| `pg_aios` **[18]** | View of I/O operations in progress | – | – |
| `pg_stat_io` | View of I/O totals per process type. Reports bytes and WAL activity **[18]**. | – | – |

## Sources

- [Database file layout](https://www.postgresql.org/docs/18/storage-file-layout.html)
- [Server configuration](https://www.postgresql.org/docs/18/runtime-config.html)
- [PostgreSQL 18 release notes](https://www.postgresql.org/docs/18/release-18.html)
