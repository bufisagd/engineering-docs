---
description: Options of pg_dump, pg_restore, and pg_dumpall in PostgreSQL 18, the formats, and common errors.
owner: Claude
status: draft
level: beginner
topics: [postgresql, storage]
last_reviewed:
---

# Backup commands

**Scope:** `pg_dump`, `pg_restore`, and `pg_dumpall` in PostgreSQL 18. **[18]** marks what is new in version 18. For the steps, see [Back up and restore one database](../../how-to/postgresql/back-up-and-restore-one-database.md). For what a dump leaves out, see [Logical backups](../../explanations/postgresql/logical-backups.md#what-isnt-in-it). Physical backups aren't covered here.

> **Status: draft.** The formats, the exit codes, and the main options were tested in December 2026 on PostgreSQL 18.7.

## Which command?

| Goal | Command |
|---|---|
| One database, normal case | `pg_dump -d shop -Fc -f shop.dump` |
| One large database, several processes | `pg_dump -d shop -Fd -j 4 -f shop.dir` |
| Readable SQL | `pg_dump -d shop -f shop.sql` |
| Only the structure | `pg_dump -d shop -s -f schema.sql` |
| Roles and their passwords | `pg_dumpall --globals-only -f globals.sql` |
| Everything on the server, as SQL | `pg_dumpall -f all.sql` |

## Formats

| Option | Format | Restore with | Parallel dump | Parallel restore |
|---|---|---|---|---|
| `-Fp` | Plain SQL, the default | `psql` | No | No |
| `-Fc` | Custom, compressed | `pg_restore` | No | Yes |
| `-Fd` | Directory, compressed | `pg_restore` | Yes | Yes |
| `-Ft` | Tar | `pg_restore` | No | No |

## Options of `pg_dump`

| Option | Meaning |
|---|---|
| `-f <file>` | Output file or directory |
| `-j <n>` | Number of processes. Only with `-Fd`. |
| `-n <schema>`, `-N <schema>` | Only this schema, not this schema |
| `-t <table>`, `-T <table>` | Only this table, not this table |
| `--exclude-table-data=<table>` | Keeps the structure, but not the rows |
| `-s`, `-a` | Only the structure, only the data |
| `-C` | Also creates the database, with its settings and privileges |
| `-O`, `-x` | Without owners, without privileges |
| `--statistics` **[18]** | Also saves the planner statistics. Off by default. |

`-n` and `-t` don't include objects that the selected ones need. Such a dump may not restore into an empty database.

## Options of `pg_restore`

| Option | Meaning |
|---|---|
| `-d <database>` | Target. Without it, use `-f`: `-f -` prints the SQL. |
| `-l` | Lists the contents, restores nothing |
| `-L <file>` | Restores only the entries of an edited list |
| `-j <n>` | Number of processes. Not together with `-1`. |
| `-e` | Stops at the first error. By default, it **continues**. |
| `-1` | All or nothing, in one transaction |
| `-n`, `-t`, `-s`, `-a` | As above, but `-t` restores **no** keys, indexes, or constraints |
| `-O`, `-x` | Without owners, without privileges |
| `-c --if-exists` | **Drops objects before it creates them** |
| `-C` | Creates the database. `-d` is then only the first connection, for example `postgres`. |

Restore plain SQL with `psql -X -v ON_ERROR_STOP=1 -d shop -f shop.sql`.

## Exit codes and versions

| Fact | Consequence |
|---|---|
| A failure returns a code other than `0` | Check it in every script |
| The file can exist after a failure | A file alone proves nothing |
| `pg_dump` works with older servers, not with newer ones | For an upgrade, use the `pg_dump` of the **new** version |
| Statistics aren't saved by default | Run `vacuumdb --analyze-only -d <database>` after a restore |
| A dump normally restores into the same or a newer major version | Going back to an older one isn't supported |

## Common errors

| Error | Fix |
|---|---|
| `aborting because of server version mismatch` | Use a newer `pg_dump` |
| `input file appears to be a text format dump` | It is plain SQL. Use `psql`. |
| `could not read from input file: end of file` | The file is incomplete. Use another backup. |
| `role "x" does not exist` | Create the roles first, or use `-O -x` |
| `relation "x" already exists` | Restore into an empty database |
| `permission denied for table x` | Use a role that can read everything |

> **Security:** dumps contain your data, and `--globals-only` contains password hashes. Set `umask 077` before you create them, encrypt copies on other machines, and never put them in Git.

> **Security:** restoring runs the commands in the file. Restore only dumps that you trust, because the dump of an unknown server can contain harmful code.

## Sources

- [pg_dump](https://www.postgresql.org/docs/18/app-pgdump.html), [pg_restore](https://www.postgresql.org/docs/18/app-pgrestore.html), [pg_dumpall](https://www.postgresql.org/docs/18/app-pg-dumpall.html)
- [SQL dump](https://www.postgresql.org/docs/18/backup-dump.html)
