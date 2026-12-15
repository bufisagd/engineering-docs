---
description: The essential PostgreSQL 18 terms for newcomers, with the main RHEL paths and commands.
owner: Claude
status: draft
level: beginner
topics: [postgresql, architecture]
last_reviewed:
---

# PostgreSQL 18 essential terms

**Scope:** the words you need first, for PostgreSQL 18. Paths are for PGDG packages on RHEL.

More detail: [Operations reference](postgresql-18-operations-reference.md) (intermediate) · [Internals reference](postgresql-18-internals-reference.md) (advanced)

## Structure

| Term | Meaning |
|---|---|
| Server (instance) | The running PostgreSQL program. |
| Database cluster | All databases in one data directory, managed by one server. Not a group of machines. |
| Data directory | The folder that holds the cluster's files. Also called `PGDATA`. |
| Database | A separate collection of data. Each connection uses one database. |
| Schema | A folder-like group of tables inside a database. The default is `public`. |
| Table | Data in rows and columns. |
| Index | An extra structure that helps to find rows quickly. |
| Role | A user or a group. |
| Superuser | A role that may do everything. Usually `postgres`. |
| Extension | An add-on, installed with `CREATE EXTENSION`. |

## How it works

| Term | Meaning |
|---|---|
| Postmaster | The main process. It accepts connections. |
| Backend | The process that serves one connection. |
| Shared buffers | Memory where PostgreSQL keeps data in use. |
| Transaction | A group of changes that succeed or fail together. |
| Commit | Make a transaction's changes permanent. |
| Rollback | Cancel a transaction's changes. |
| Lock | A reservation that prevents conflicting changes. |
| WAL | Write-ahead log. Every change is recorded here first, so that it survives a crash. |
| Autovacuum | Automatic cleanup of old row versions. |
| Query plan | The steps PostgreSQL chooses to run a query. Shown by `EXPLAIN`. |

## Safety

| Term | Meaning |
|---|---|
| Backup | A separate copy of the data, used to restore it. |
| Primary | The server that accepts changes. |
| Standby | A second server that follows the primary. It does not replace a backup. |

## Where things are on RHEL

| Item | Location |
|---|---|
| Service | `postgresql-18` |
| Programs | `/usr/pgsql-18/bin/` |
| Data directory | `/var/lib/pgsql/18/data/` |
| Main settings | `/var/lib/pgsql/18/data/postgresql.conf` |
| Who may connect | `/var/lib/pgsql/18/data/pg_hba.conf` |
| Server log | `/var/lib/pgsql/18/data/log/` |

## Useful `psql` commands

| Command | Shows or does |
|---|---|
| `\l` | List databases |
| `\c shop` | Connect to the database `shop` |
| `\dt` | List tables |
| `\d orders` | Describe the table `orders` |
| `\du` | List roles |
| `\?` | Help |
| `\q` | Quit |

## Sources

- [PostgreSQL 18 glossary](https://www.postgresql.org/docs/18/glossary.html)
- [psql](https://www.postgresql.org/docs/18/app-psql.html)
