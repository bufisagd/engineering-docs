---
description: Back up one PostgreSQL 18 database with pg_dump, restore it, and rescue single tables.
owner: Claude
status: draft
level: beginner
topics: [postgresql, storage]
last_reviewed:
---

# Back up and restore one database

**Use case:** you need a copy of a database before a risky change, for a test system, or to move it to a newer server.

**Outcome:** a checked dump file, and a restore that you compared with the original.

> **Status: draft.** The `pg_dump` and `pg_restore` commands were tested in December 2026 on PostgreSQL 18.7, on Ubuntu. Not yet run on RHEL.

This isn't enough as the only backup of a production system, because it can't restore to a moment between two dumps. See [Logical backups](../../explanations/postgresql/logical-backups.md).

## Scope and prerequisites

- A role that can read everything in the database. The examples use `postgres` on the server.
- Free disk space. Ask PostgreSQL for the size: `SELECT pg_size_pretty(pg_database_size('shop'));`. A compressed dump is usually smaller.
- A `pg_dump` that isn't older than the server you back up. To move to a newer PostgreSQL version, use the `pg_dump` of the new version.

## 1. Prepare a private folder

A dump contains all your data, so protect it like the database:

```bash
sudo install -d -o postgres -g postgres -m 700 /var/lib/pgsql/dumps
sudo -iu postgres
cd /var/lib/pgsql/dumps
```

## 2. Dump the database and the roles

```bash
umask 077
name="shop-$(date +%F-%H%M)"
pg_dump -d shop -Fc -f "$name.dump" && echo "dump ok"
pg_dumpall --globals-only -f "$name-globals.sql" && echo "globals ok"
```

Both lines must say `ok`. If not, the files are incomplete, so delete them.

For a large database, use the directory format with several processes. Start with half the number of CPU cores:

```bash
pg_dump -d shop -Fd -j 4 -f "$name.dir"
```

## 3. Check the file

```bash
pg_restore -l "$name.dump" | grep -c "TABLE DATA"
pg_restore -f /dev/null "$name.dump" && echo "readable"
```

The first command counts the tables with data. The second reads the whole file without a database, and finds most damage. Then copy both files to **another machine**.

## 4. Restore into a new database

On another server, create the roles first. Read the file before you run it, because it also contains the superuser:

```bash
less "$name-globals.sql"
```

Then restore into an **empty** database:

```bash
createdb -O shop_user shop_restored
pg_restore -d shop_restored --exit-on-error -j 4 "$name.dump" && echo "restore ok"
vacuumdb --analyze-only -d shop_restored
```

If the roles don't exist on the target and you don't need them, add `--no-owner --no-privileges`. Everything then belongs to the role that restores.

> **Warning:** `--clean` drops objects in the target database before it restores them. Don't use it unless you are sure which database you are connected to.

## 5. Validate

Compare the number of rows of your most important tables in both databases, and a sum:

```sql
SELECT count(*), sum(amount) FROM public.orders;
```

If people changed the original after the dump, small differences are normal. Also check settings that aren't restored, such as `search_path`:

```sql
SELECT coalesce(d.datname, 'all databases') AS database,
       coalesce(r.rolname, 'all roles') AS role, s.setconfig
FROM pg_db_role_setting AS s
LEFT JOIN pg_database AS d ON d.oid = s.setdatabase
LEFT JOIN pg_roles AS r ON r.oid = s.setrole;
```

Write down how long the restore took. You will be asked.

## Rescue rows of one table

Don't restore over live data. Restore the whole dump into a separate database as in step 4, then copy only what is missing:

```bash
psql -d shop_restored -c "\copy (SELECT * FROM library.loans) TO 'loans.csv' CSV HEADER"
psql -d shop -c "CREATE TABLE library.loans_rescue (LIKE library.loans)"
psql -d shop -c "\copy library.loans_rescue FROM 'loans.csv' CSV HEADER"
```

Compare the two tables, then insert the missing rows in a transaction. Because `loan_id` is an identity column, the insert needs `OVERRIDING SYSTEM VALUE`:

```sql
BEGIN;
INSERT INTO library.loans OVERRIDING SYSTEM VALUE
SELECT r.* FROM library.loans_rescue AS r
WHERE NOT EXISTS (SELECT FROM library.loans AS l WHERE l.loan_id = r.loan_id);
```

Check the number of rows, then `COMMIT` or `ROLLBACK`, and drop `library.loans_rescue`.

## Risks and recovery notes

- `pg_dump` holds a light lock on each table until it finishes. Don't run it at the same time as a schema change.
- `--clean` and a wrong `-d` can destroy a live database. Check the name before you press Enter.
- If a command fails, look up the message in [Common errors](../../references/postgresql/backup-commands.md#common-errors).

## Related

- [Backup commands](../../references/postgresql/backup-commands.md)
- [Schedule a script with cron](schedule-a-script-with-cron.md)
- [SQL dump](https://www.postgresql.org/docs/18/backup-dump.html)
