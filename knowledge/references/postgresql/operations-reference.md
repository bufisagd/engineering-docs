---
description: Terms, default settings, and monitoring views for operating PostgreSQL 18 day to day.
owner: Claude
status: draft
level: intermediate
topics: [postgresql, configuration, monitoring, vacuum, wal, replication]
last_reviewed:
---

# Operations reference

**Scope:** PostgreSQL 18. Defaults are from the official documentation; your packages or configuration may differ. **[18]** marks what is new or changed in version 18.

> **Status: draft.** Based on the official PostgreSQL 18 documentation. Not yet reviewed by a second person.

See also: [Essential terms](terms.md) (beginner) · [Internals reference](internals-reference.md) (advanced)

**Contents:** [Monitoring views](#monitoring-views) · [Memory and connections](#memory-and-connections) · [Transactions and locks](#transactions-and-locks) · [Vacuum](#vacuum) · [WAL and recovery](#wal-and-recovery) · [Replication](#replication) · [Query plans](#query-plans)

How a setting takes effect:

| Change requires | Meaning |
|---|---|
| Session | Can be set for one session, role, or database |
| Reload | `SELECT pg_reload_conf();` |
| Restart | `sudo systemctl restart postgresql-18`, which disconnects everyone |

### Where a value comes from

If a setting is made in several places, the lowest one in this table wins:

| Place | Set with |
|---|---|
| Built-in default | |
| `postgresql.conf` | An editor, then a reload or restart |
| `postgresql.auto.conf` | `ALTER SYSTEM`, then a reload or restart |
| Database | `ALTER DATABASE ... SET`, for new sessions |
| Role | `ALTER ROLE ... SET`, for new sessions |
| Role in one database | `ALTER ROLE ... IN DATABASE ... SET`, for new sessions |
| Session | `SET` |
| Transaction | `SET LOCAL` |

`source`, `sourcefile`, and `pending_restart` in `pg_settings` show where the current value comes from. `pg_file_settings` shows mistakes in the files.

## Monitoring views

| View | Answers |
|---|---|
| `pg_stat_activity` | What is each process doing, and what is it waiting for? |
| `pg_locks` | Which locks are held or awaited? |
| `pg_stat_user_tables` | How is each table used, and when was it last vacuumed? Includes total vacuum time **[18]**. |
| `pg_stat_user_indexes` | Is each index used? |
| `pg_stat_database` | What are the totals per database, such as temporary files and deadlocks? |
| `pg_stat_checkpointer` | How often do checkpoints run, and why? |
| `pg_stat_archiver` | Is WAL archiving succeeding? |
| `pg_stat_replication` | How far behind is each standby? Query it on the primary. |
| `pg_replication_slots` | Which slots exist, and do they retain WAL? |
| `pg_stat_statements` | Which queries use the most time? An extension that must be in `shared_preload_libraries`. |
| `pg_stat_ssl` | Is each session encrypted? |
| `pg_settings` | What is each setting's value, and is a restart pending? |

## Memory and connections

| Setting | Meaning | Default | Change requires |
|---|---|---|---|
| `shared_buffers` | Shared cache of data pages | 128 MB | Restart |
| `work_mem` | Memory limit per sort or hash operation | 4 MB | Session |
| `hash_mem_multiplier` | Multiplies `work_mem` for hash operations | 2.0 | Session |
| `maintenance_work_mem` | Memory for `VACUUM`, `CREATE INDEX`, and similar | 64 MB | Session |
| `effective_cache_size` | Planner's estimate of available cache. Allocates nothing. | 4 GB | Session |
| `max_connections` | Maximum concurrent connections | 100 | Restart |

## Transactions and locks

| Term | Definition |
|---|---|
| MVCC | Changes create new row versions, so reads and writes don't block each other. |
| Snapshot | Decides which transactions' changes a query can see. |
| Row lock | Held by a transaction that changes a row. Blocks other writers, not plain reads. |
| `ACCESS EXCLUSIVE` | The strongest table lock. Blocks even `SELECT`. All modes: [Lock modes](lock-modes.md). |
| Deadlock | Transactions waiting for each other in a circle. PostgreSQL cancels one of them. |
| Idle in transaction | A session that opened a transaction and is doing nothing. Holds locks and delays vacuum. |

| Isolation level | Behavior |
|---|---|
| Read Committed (default) | Each statement gets a new snapshot. |
| Repeatable Read | One snapshot for the whole transaction. The application must retry on conflicts. |
| Serializable | As if transactions ran one at a time. The application must retry on conflicts. |

| Setting | Meaning | Default |
|---|---|---|
| `lock_timeout` | Maximum wait for a lock | 0 (off) |
| `statement_timeout` | Maximum run time of a statement | 0 (off) |
| `idle_in_transaction_session_timeout` | Ends sessions idle in a transaction | 0 (off) |
| `log_lock_waits` | Logs waits longer than `deadlock_timeout` (1 s) | `off` |

## Vacuum

| Term | Definition |
|---|---|
| Dead tuple | A row version that no transaction can see any more. |
| Bloat | Space beyond what the live data needs. |
| `VACUUM` | Makes the space of dead tuples reusable. Runs alongside normal work. |
| `VACUUM FULL` | Rewrites the table to its smallest size. Blocks all access meanwhile. |
| `ANALYZE` | Updates the statistics used by the planner. |

| Setting | Meaning | Default |
|---|---|---|
| `autovacuum_vacuum_threshold` | Base number of dead tuples | 50 |
| `autovacuum_vacuum_scale_factor` | Fraction of the table added to the base | 0.2 |
| `autovacuum_vacuum_max_threshold` **[18]** | Upper limit on the calculated trigger point | 100,000,000 |
| `autovacuum_max_workers` **[18]** | Maximum concurrent workers. Needs only a reload since 18. | 3 |

Autovacuum starts when the number of dead tuples exceeds:

```text
threshold + scale_factor * number_of_rows     (at most max_threshold)
```

Example: a table with 10 million rows is vacuumed after about 2 million dead tuples.

## WAL and recovery

| Term | Definition |
|---|---|
| WAL segment | One file in `pg_wal`, 16 MB by default. **Never delete these by hand.** |
| Checkpoint | Writes all changed pages, and marks where crash recovery starts. |
| Base backup | A physical copy of the whole cluster, for example from `pg_basebackup`. |
| Logical backup | An export of objects and data, from `pg_dump`. |
| PITR | Point-in-time recovery: a base backup plus archived WAL, replayed to a chosen moment. |

| Setting | Meaning | Default | Change requires |
|---|---|---|---|
| `wal_level` | How much is logged: `minimal`, `replica`, `logical` | `replica` | Restart |
| `max_wal_size` | Soft limit on WAL between checkpoints | 1 GB | Reload |
| `checkpoint_timeout` | Maximum time between automatic checkpoints | 5 min | Reload |
| `synchronous_commit` | What a commit waits for | `on` | Session |
| `fsync` | Forces writes to disk. Don't turn off if you need the data. | `on` | Reload |

## Replication

| Term | Definition |
|---|---|
| Streaming replication | Sends WAL to a standby as it is generated. Copies the whole cluster. |
| Logical replication | Sends row changes of selected tables. |
| Hot standby | A standby that also answers read-only queries. |
| Replication slot | Keeps the WAL that a consumer, such as a standby, still needs. Can fill the disk if the consumer is gone. |
| Replication lag | How far a standby is behind. |
| Promotion | Turns a standby into a primary. |

| Setting | Meaning | Default |
|---|---|---|
| `max_slot_wal_keep_size` | Maximum WAL that slots may retain | -1 (unlimited) |
| `idle_replication_slot_timeout` **[18]** | Invalidates slots that are inactive for longer than this | 0 (off) |
| `synchronous_standby_names` | Standbys that a commit waits for | empty |

## Query plans

| Term | Definition |
|---|---|
| `EXPLAIN` | Shows the estimated plan without running the query. |
| `EXPLAIN ANALYZE` | **Runs the query** and shows what happened. Includes buffer usage by default **[18]**. |
| Sequential scan | Reads the whole table. |
| Index scan | Finds rows through an index, then reads them from the table. |
| Index-only scan | Answers from the index, mostly without reading the table. |
| Bitmap heap scan | Collects matching locations first, then reads the pages in order. |
| Skip scan **[18]** | Uses a multicolumn B-tree index without an equality condition on its first column. |

## Sources

- [Server configuration](https://www.postgresql.org/docs/18/runtime-config.html)
- [Monitoring statistics](https://www.postgresql.org/docs/18/monitoring-stats.html)
- [PostgreSQL 18 release notes](https://www.postgresql.org/docs/18/release-18.html)
