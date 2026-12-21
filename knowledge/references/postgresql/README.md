# PostgreSQL references

PostgreSQL terms, commands, settings, and views to look up, grouped by the stages of the [PostgreSQL DBA learning path](../../../learning-paths/postgresql-dba.md). A document that is useful in several stages is listed in the first one that needs it.

## Stage 1: Linux and installation

| Level | Document | About |
|---|---|---|
| Beginner | [Linux commands for DBAs](linux-commands.md) | Linux commands that a PostgreSQL DBA uses on RHEL and Rocky Linux: files, permissions, packages, services, logs, disk, and network. |
| Beginner | [Bash scripting](bash-scripting.md) | Bash syntax for small DBA scripts: variables, conditions, loops, exit codes, PostgreSQL commands, and cron times. |
| Beginner | [psql commands](psql-commands.md) | Meta-commands, options, and settings of psql, the command line client of PostgreSQL 18. |

## Stage 2: PostgreSQL basics

| Level | Document | About |
|---|---|---|
| Beginner | [Essential terms](terms.md) | The essential PostgreSQL 18 terms for newcomers, with the main RHEL paths. |
| Beginner | [SQL statements](sql-statements.md) | Short syntax of the SQL statements, data types, and constraints that beginners need in PostgreSQL 18. |
| Beginner | [Functions and operators](functions-and-operators.md) | Operators and functions for numbers, text, dates, NULL, and aggregates in PostgreSQL 18, with results. |
| Beginner | [Privileges and authentication](privileges-and-authentication.md) | Role attributes, privileges, predefined roles, pg_hba.conf fields and methods, and access errors in PostgreSQL 18. |
| Beginner | [Backup commands](backup-commands.md) | Options of pg_dump, pg_restore, and pg_dumpall in PostgreSQL 18, the formats, and common errors. |

## Stage 3: How PostgreSQL works

| Level | Document | About |
|---|---|---|
| Intermediate | [Operations reference](operations-reference.md) | Terms, default settings, and monitoring views for operating PostgreSQL 18 day to day. |
| Intermediate | [Lock modes](lock-modes.md) | Table and row lock modes in PostgreSQL 18, which statements take them, and which ones conflict. |

## Stage 4: Security

| Level | Document | About |
|---|---|---|
| Intermediate | [Security settings](security-settings.md) | TLS modes and settings, logging settings, openssl commands, and pgcrypto functions for PostgreSQL 18. |

## Stage 5: Performance and troubleshooting

| Level | Document | About |
|---|---|---|
| Advanced | [Internals reference](internals-reference.md) | Terms, files, processes, and settings for the storage, transaction, and I/O internals of PostgreSQL 18. |
