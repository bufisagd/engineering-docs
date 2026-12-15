---
description: Find out what fills pg_wal or causes frequent checkpoints in PostgreSQL 18.
owner: Claude
status: draft
level: intermediate
topics: [postgresql, wal, troubleshooting]
last_reviewed:
---

# Diagnose WAL growth in PostgreSQL

**Use case:** the `pg_wal` directory keeps growing, or checkpoints run too often.

**Outcome:** you find the cause, and disk usage returns to normal.

> **Status: draft.** Written for PostgreSQL 18. The queries were tested on version 16, except for `inactive_since` and `pg_stat_checkpointer`, which do not exist there and follow the version 18 documentation. Validate on a test system before production use.

> **Warning:** never delete files from `pg_wal` by hand, even when the disk is full. Doing so can make the cluster unrecoverable.

## Scope and prerequisites

- A superuser, or a role with `pg_monitor` for the queries. Configuration changes and dropping slots need more rights.
- If the disk is nearly full, add space first if you can. PostgreSQL shuts down when it cannot write WAL.

## 1. Measure the WAL

```sql
SELECT count(*) AS files, pg_size_pretty(sum(size)) AS total
FROM pg_ls_waldir();

SHOW max_wal_size;
```

A total near or below `max_wal_size` is normal. If it is far above, something is retaining WAL: continue with steps 2 and 3. If the size is fine but checkpoints are frequent, go to step 4.

## 2. Check replication slots

An abandoned slot is a common cause.

```sql
SELECT slot_name, slot_type, active, inactive_since, wal_status,
       pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), restart_lsn)) AS retained
FROM pg_replication_slots
ORDER BY restart_lsn;
```

Look for `active = f` with a large `retained` value. (`inactive_since` requires version 17 or later.)

- **The consumer still exists:** bring the standby or subscriber back. The WAL is released as it catches up.
- **The consumer is gone for good:** drop the slot.

> **Warning:** a consumer whose slot is dropped may have to be rebuilt from scratch. Confirm with its owner first.

```sql
SELECT pg_drop_replication_slot('old_standby');
```

## 3. Check WAL archiving

If `archive_mode` is on, PostgreSQL keeps each segment until it has been archived successfully.

```sql
SHOW archive_mode;

SELECT archived_count, last_archived_time,
       failed_count, last_failed_wal, last_failed_time
FROM pg_stat_archiver;
```

If `last_failed_time` is more recent than `last_archived_time`, archiving is failing. Find the reason in the server log, then fix the archive destination: typical causes are a full disk, permissions, or the network. PostgreSQL retries automatically.

Do not replace `archive_command` with one that always succeeds just to free space. That leaves a gap, and you cannot recover past it without a new base backup.

If both steps found nothing, check `SHOW wal_keep_size;`, which sets a minimum amount of WAL to keep.

## 4. Check the checkpoint frequency

```sql
SELECT num_timed, num_requested, num_done, buffers_written, stats_reset
FROM pg_stat_checkpointer;
```

`num_timed` counts checkpoints triggered by the timeout. `num_requested` counts the others, including those triggered by WAL volume. If `num_requested` is a large share of the total, `max_wal_size` is probably too small for the workload.

The log confirms the reason. Checkpoints triggered by volume appear as `checkpoint starting: wal`:

```bash
sudo sh -c 'grep -h "checkpoint starting" /var/lib/pgsql/18/data/log/*.log | tail -20'
```

If many checkpoints are triggered by volume, continue with [Tune WAL size and retention](postgresql-tune-wal-size.md) (advanced).

## 5. Validate

Old files are removed or recycled at a checkpoint. Wait for the next one, or run `CHECKPOINT;` (this causes a burst of I/O). Then:

- Repeat step 1: the total should fall towards `max_wal_size`
- Repeat step 2: no inactive slot should retain a large amount

To stop an abandoned slot from filling the disk again, [limit what slots can retain](postgresql-tune-wal-size.md#2-limit-what-slots-can-retain).

## Risks and recovery notes

- Dropping a replication slot cannot be undone. Its consumer may have to be rebuilt.
- Files deleted by hand from `pg_wal` can make the cluster unrecoverable. If that has happened, do not restart the server, and get help first.
- If the disk is already full, add space and then start the server. It runs crash recovery by itself.

## Related

- [The write-ahead log and checkpoints](../explanations/postgresql-wal-and-checkpoints.md)
- [WAL terms and defaults](../references/postgresql-operations-reference.md#wal-and-recovery)
- [Official documentation: WAL configuration](https://www.postgresql.org/docs/18/wal-configuration.html)
