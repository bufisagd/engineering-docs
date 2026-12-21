---
description: Find out what fills a disk on a PostgreSQL 18 server, and free space without damaging the database.
owner: Claude
status: draft
level: beginner
topics: [postgresql, rhel, storage, troubleshooting]
last_reviewed:
---

# Find what uses disk space

**Use case:** a disk on a database server is nearly full, or an alert says so.

**Outcome:** you know which files or tables use the space, and you free some of it safely.

> **Status: draft.** The SQL was tested in December 2026 on PostgreSQL 18.7. Paths are for PGDG packages on RHEL.

> **Warning:** never delete files inside the data directory by hand. This includes `pg_wal`. The files look like old logs, but PostgreSQL needs them, and may not start without them.

If the disk is **already full and PostgreSQL has stopped**, start with [PostgreSQL service does not start](../../../runbook/troubleshooting/postgresql-service-does-not-start.md#f-disk-full).

## Scope and prerequisites

- `sudo` on the server, and a superuser connection or a member of `pg_monitor`

## 1. Find the full disk

```bash
df -h
df -i
```

The first shows space. The second shows inodes, the number of files a disk can hold. If `IUse%` is 100%, there are too many small files, and freeing space doesn't help.

## 2. Find the large directory

Start at the mount point of the full disk, and go down step by step. `-x` stays on this disk:

```bash
sudo du -xh --max-depth=1 /var | sort -h | tail
```

Repeat with the largest directory.

| Large directory | Go to |
|---|---|
| `/var/lib/pgsql/18/data/base` | Step 3 |
| `/var/lib/pgsql/18/data/pg_wal` | [Diagnose WAL growth](diagnose-wal-growth.md) |
| `/var/lib/pgsql/18/data/log`, `/var/log` | Step 4 |
| `/home`, `/tmp`, or a backup folder | Step 4 |

If `df` shows much more than `du`, a program still holds a file that was deleted. Its space is free only after the program closes it:

```bash
sudo dnf install -y lsof
sudo lsof +L1
```

## 3. Find the large database and table

```sql
SELECT datname, pg_size_pretty(pg_database_size(datname)) AS size
FROM pg_database
WHERE datallowconn
ORDER BY pg_database_size(datname) DESC;
```

Connect to the largest one, and list its tables. The size includes indexes and large values:

```sql
SELECT n.nspname AS schema, c.relname AS table_name,
       pg_size_pretty(pg_total_relation_size(c.oid)) AS total,
       pg_size_pretty(pg_relation_size(c.oid))       AS rows_only,
       pg_size_pretty(pg_indexes_size(c.oid))        AS indexes
FROM pg_class AS c
JOIN pg_namespace AS n ON n.oid = c.relnamespace
WHERE c.relkind IN ('r', 'm')
  AND n.nspname NOT IN ('pg_catalog', 'information_schema')
ORDER BY pg_total_relation_size(c.oid) DESC
LIMIT 10;
```

## 4. Free space safely

| What | Safe action |
|---|---|
| Old backups and exports | Delete them **after** you checked that newer ones can be restored |
| Old PostgreSQL logs in `data/log` | Delete finished files, not the current one. Then set a rotation. |
| System journal | `sudo journalctl --vacuum-size=500M` |
| Package cache | `sudo dnf clean all` |
| Rows that nobody needs | Ask the owner first. `DELETE` alone doesn't shrink the file. |
| A bloated table | [Control table bloat](control-table-bloat.md), then [Reclaim table space](reclaim-table-space.md) |

`VACUUM FULL` needs room for a second copy of the table, and locks it. On a full disk it makes things worse.

If the data is simply growing, the right answer is a larger disk.

## 5. Validate

Run `df -h` again. Then make sure that PostgreSQL can write:

```sql
CREATE TEMP TABLE space_test AS SELECT generate_series(1, 1000);
```

## 6. Prevent a repeat

- Alert at 80%, not at 95%. You need time to act.
- Record the size of each database every day. A straight line tells you the date when the disk is full.
- Put backups on another machine.

## Risks and recovery notes

- Deleting a file can't be undone. Move it to another disk first if you aren't sure.
- `du` on a large directory adds disk load. On a busy server, start it with `sudo nice ionice -c3 du ...`.

## Related

- [How Linux runs PostgreSQL](../../explanations/postgresql/how-linux-runs-postgresql.md)
- [Linux commands for DBAs](../../references/postgresql/linux-commands.md)
- [Database object size functions](https://www.postgresql.org/docs/18/functions-admin.html#FUNCTIONS-ADMIN-DBSIZE)
