---
description: Meta-commands, options, and settings of psql, the command line client of PostgreSQL 18.
owner: Claude
status: draft
level: beginner
topics: [postgresql]
last_reviewed:
---

# psql commands

**Scope:** the most used commands of `psql` 18. Commands that begin with `\` belong to `psql`, not to SQL. They need no semicolon, and don't work in other clients.

> **Status: draft.** The commands were tested in December 2026 with psql 18.7.

## Connect

```bash
psql -h localhost -p 5432 -U shop_user -d shop
psql "postgresql://shop_user@localhost:5432/shop?sslmode=require"
```

| Option | Meaning |
|---|---|
| `-h`, `-p`, `-U`, `-d` | Host, port, role, database |
| `-c "SQL"` | Runs one command, then ends |
| `-f file.sql` | Runs a file |
| `-1` | Runs everything in one transaction |
| `-X` | Doesn't read `~/.psqlrc` |
| `-A -t` | Prints values only |
| `--csv` | Prints CSV |
| `-v ON_ERROR_STOP=1` | Stops a file at the first error |

Without options, `psql` uses the variables `PGHOST`, `PGPORT`, `PGUSER`, and `PGDATABASE`, if they are set. Don't put a password into the command. Let `psql` ask, or use `~/.pgpass`.

## The prompt

| Prompt | Meaning |
|---|---|
| `shop=>` | Ready, normal role |
| `shop=#` | Ready, **superuser** |
| `shop->` | The statement isn't finished. Usually a `;` is missing. |
| `shop'>` | A quote is still open |
| `shop=*>` | You are in a transaction |
| `shop=!>` | The transaction failed. Run `ROLLBACK`. |

Ctrl+C cancels the current input or query.

## Look around

| Command | Shows |
|---|---|
| `\conninfo` | Who and where you are |
| `\l` | Databases |
| `\c shop` | Connects to another database |
| `\dn` | Schemas |
| `\dt library.*` | Tables of a schema |
| `\d library.books` | Columns, indexes, and constraints of a table |
| `\di`, `\dv`, `\dm`, `\ds` | Indexes, views, materialized views, sequences |
| `\df`, `\sf name` | Functions, source of a function |
| `\du`, `\drg` | Roles, memberships |
| `\dp`, `\ddp` | Privileges, default privileges |
| `\dx` | Extensions |
| `\dconfig work_mem` | A setting. Without a name: all settings that aren't at their default. |

Add `+` for more details, such as sizes: `\dt+`, `\l+`. `\dt` without a pattern shows only tables in your search path.

## Work with queries

| Command | What it does |
|---|---|
| `\x auto` | Shows wide rows vertically |
| `\timing` | Shows how long each statement takes |
| `\g`, `\gx` | Runs the query, runs it with a vertical result |
| `\watch 5` | Repeats the last query every 5 seconds |
| `\e` | Opens the query in an editor |
| `\i file.sql` | Runs a file |
| `\o file.txt`, `\o` | Sends results to a file, stops that |
| `\pset null '(null)'` | Makes null visible |
| `\copy t TO 'file.csv' CSV HEADER` | Exports to a file on **your** computer |
| `\copy t FROM 'file.csv' CSV HEADER` | Imports from it |
| `\password dewi` | Sets a password, without showing it in the log |

## Variables

| Command | Meaning |
|---|---|
| `\set limit 5` | Sets a variable |
| `:limit` | Inserts it as it is |
| `:'name'`, `:"name"` | Inserts it as a text, or as an object name, with correct quotes |

## Help and exit

| Command | What it does |
|---|---|
| `\?` | Lists all `psql` commands |
| `\h ALTER TABLE` | Shows the syntax of a statement |
| `\q` | Ends `psql` |

If the result fills the screen, you are in a pager. The space bar goes on, `q` leaves it.

## A useful `~/.psqlrc`

```text
\set QUIET 1
\timing on
\x auto
\pset null '(null)'
\set HISTSIZE 5000
\set QUIET 0
```

## Sources

- [psql](https://www.postgresql.org/docs/18/app-psql.html)
- [Environment variables](https://www.postgresql.org/docs/18/libpq-envars.html), [Password file](https://www.postgresql.org/docs/18/libpq-pgpass.html)
