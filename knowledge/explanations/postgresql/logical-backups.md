---
description: What a logical backup with pg_dump in PostgreSQL 18 contains, what it leaves out, and when you need another kind of backup.
owner: Claude
status: draft
level: beginner
topics: [postgresql, storage]
last_reviewed:
---

# Logical backups in PostgreSQL

A **logical backup** describes your database as commands: create this table, insert these rows. `pg_dump` makes one, and `pg_restore` or `psql` runs it again. It is the easiest backup to understand. It is also the one that people trust too much.

> **Status: draft.** The behavior was checked on PostgreSQL 18.7. Not yet reviewed by a second person.

## Two kinds of backup

Imagine that you want to save a house. You can write down the building plan and a list of everything inside, or you can copy the house brick by brick.

| | Logical: the plan | Physical: the bricks |
|---|---|---|
| Tool | `pg_dump` | `pg_basebackup`, pgBackRest |
| Contains | Commands and rows of one database | All files of the whole server |
| Restore to another PostgreSQL version | Yes, the same or newer | No, only the same major version |
| Restore one table | Yes | Not directly |
| Restore to any moment | **No**, only to the moment of the dump | Yes, together with the archived WAL |
| Restoring a large database | Slow, because all indexes are built again | Faster |

They answer different needs. A production system usually has physical backups for disasters, and logical ones for single tables, copies, and upgrades.

## Why it is safe while people work

A dump can take hours, and people keep changing data. Still, the result is consistent. `pg_dump` works in one transaction, and sees the database as it was when it began. This works because PostgreSQL keeps old row versions for those who still need them.

It has two costs:

- It holds a light lock on each table. Reading and writing continue, but a change to a table, such as `ALTER TABLE`, has to wait. If it waits, other queries on the table queue behind it.
- During a long dump, vacuum can't remove the old row versions, so busy tables can grow.

## What isn't in it

`pg_dump` saves one database. These are missing:

| Missing | Why | What to do |
|---|---|---|
| Roles and passwords | They belong to the server | `pg_dumpall --globals-only` |
| Tablespace definitions | They belong to the server | The same command |
| `ALTER DATABASE ... SET`, and `GRANT ... ON DATABASE` | They belong to the database itself, not to its contents | Dump with `-C`, or write them down |
| `postgresql.conf` and `pg_hba.conf` | They are files | Copy them, or keep them in Git |
| Other databases | One database per dump | One dump for each |
| Everything after the dump began | It is a picture of one moment | A physical backup with WAL archiving |

The last line matters most. With a dump each night at one o'clock, a disaster at eleven in the evening costs 22 hours of work. The question isn't "do we have a backup?", but "how much may we lose, and how long may it take?"

## Text or archive

By default, `pg_dump` writes readable SQL. That is good for small databases, and for reading or editing. For everything else, use an archive format: it is compressed, you can restore only parts of it, and several processes can work at once. The [reference](../../references/postgresql/backup-commands.md#formats) compares them.

## A dump isn't a backup until you restored it

A dump can fail in quiet ways. The disk was full, the script ignored the exit code, or a role didn't exist on the new server. The file is there, and has the right name, but you find out on the worst possible day.

A backup counts only if:

1. The exit code was checked, and someone is told if it isn't `0`.
2. A copy is on **another machine**.
3. It was restored recently, and the data was compared.
4. You know how long the restore took.

## Common misunderstandings

- **"We have a standby server, so we don't need backups."** A wrong `DELETE` reaches the standby within a second.
- **"I can restore one table with `-t`."** You get the table and its rows, but not its primary key, foreign keys, or identity column. To repair data, use `--data-only`, or restore the whole dump into a separate database and copy from there.
- **"The dump is small, so something is missing."** It is compressed and has no index data, only the commands to build them. It is often much smaller than the database.

## Related

- Try it: [Back up and restore a database](../../tutorials/postgresql/back-up-and-restore-a-database.md)
- Do it at work: [Back up and restore one database](../../how-to/postgresql/back-up-and-restore-one-database.md)
- Look up an option: [Backup commands](../../references/postgresql/backup-commands.md)
- Learn physical backups: stage 7 of the [PostgreSQL DBA learning path](../../../learning-paths/postgresql-dba.md#stage-7-backup-and-high-availability)

## Sources

- [Backup and restore](https://www.postgresql.org/docs/18/backup.html), [SQL dump](https://www.postgresql.org/docs/18/backup-dump.html)
- [pg_dump](https://www.postgresql.org/docs/18/app-pgdump.html)
