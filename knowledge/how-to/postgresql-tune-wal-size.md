---
description: Set max_wal_size for your workload and limit the WAL that replication slots can retain in PostgreSQL 18.
owner: Claude
status: draft
level: advanced
topics: [postgresql, wal, replication, configuration, performance]
last_reviewed:
---

# Tune WAL size and retention in PostgreSQL

**Use case:** checkpoints run too often, or you want to be sure that a replication slot cannot fill the disk.

**Outcome:** most checkpoints run on schedule, and WAL growth has a limit.

> **Status: draft.** Written for PostgreSQL 18. The SQL was tested on version 16, except for `pg_stat_checkpointer` and `idle_replication_slot_timeout`, which do not exist there. Validate on a test system before production use.

## Scope and prerequisites

- You have followed [Diagnose WAL growth](postgresql-diagnose-wal-growth.md)
- A superuser
- You know how much disk space is free for `pg_wal`

## 1. Raise `max_wal_size`

First measure how much WAL is generated during a busy period:

```sql
SELECT pg_current_wal_lsn() AS start_lsn \gset
SELECT pg_sleep(300);
SELECT pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), :'start_lsn')) AS wal_in_5_min;
```

(`\gset` is a `psql` command that stores the result in a variable.)

As a starting point, set `max_wal_size` to two to three times the WAL generated in one `checkpoint_timeout`. For example, for 2 GB in 5 minutes:

```sql
ALTER SYSTEM SET max_wal_size = '6GB';
SELECT pg_reload_conf();
```

Make sure that the disk has room for more than this, because it is a soft limit. Crash recovery may also take longer.

## 2. Limit what slots can retain

> **Trade-off:** these settings protect the primary by giving up on the consumer. One that falls too far behind may need to be rebuilt.

```sql
ALTER SYSTEM SET max_slot_wal_keep_size = '50GB';
SELECT pg_reload_conf();
```

New in version 18, you can also invalidate slots that stay inactive too long:

```sql
ALTER SYSTEM SET idle_replication_slot_timeout = '2d';
SELECT pg_reload_conf();
```

Choose values that fit your disk and the longest outage a standby should survive.

## 3. Validate

```sql
SHOW max_wal_size;
SHOW max_slot_wal_keep_size;
SELECT num_timed, num_requested, stats_reset FROM pg_stat_checkpointer;
SELECT slot_name, active, wal_status, safe_wal_size FROM pg_replication_slots;
```

After a day, `num_timed` should have increased much more than `num_requested`. `wal_status` should be `reserved` or `extended`. If it is `unreserved`, that consumer is about to lose the WAL it needs. If it is `lost`, the slot can no longer be used.

To undo a change, run `ALTER SYSTEM RESET` with the name of the setting, then `SELECT pg_reload_conf();`.

## Risks and recovery notes

- A larger `max_wal_size` needs more disk space and can make crash recovery slower.
- A slot that exceeds its limit is invalidated, and its consumer may have to be rebuilt.
- Keep the limit for slots well below the free space on the disk.

## Related

- [The write-ahead log and checkpoints](../explanations/postgresql-wal-and-checkpoints.md)
- [WAL settings](../references/postgresql-operations-reference.md#wal-and-recovery)
- [Official documentation: replication settings](https://www.postgresql.org/docs/18/runtime-config-replication.html)
