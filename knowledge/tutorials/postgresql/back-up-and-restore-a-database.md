---
description: Dump a PostgreSQL 18 database with pg_dump, restore it under a new name, and rescue the data of one table.
owner: Claude
status: draft
level: beginner
topics: [postgresql]
last_reviewed:
---

# Back up and restore a database

A backup that nobody has restored is only a hope. In this tutorial you dump your database, restore it as a copy, and prove that both are the same. Then you "lose" some data, and bring it back.

> **Status: draft.** All SQL was run in December 2026 on PostgreSQL 18.7, on Ubuntu. The full sequence has not yet been run on RHEL.

## What you will have at the end

- A dump of `shop`, and a restored copy
- A rescued table
- A list of what a dump doesn't contain

Allow about 40 minutes.

## Prerequisites

- [Control access with roles](control-access-with-roles.md), with the roles `reporting` and `dewi`

## Step 1: Store the password

You will run many commands as `shop_user`. PostgreSQL programs can read the password from a file. Replace `your-password`:

```bash
( umask 077; echo 'localhost:5432:*:shop_user:your-password' >> ~/.pgpass )
chmod 600 ~/.pgpass
psql -h localhost -U shop_user -d shop -c "SELECT current_user"
```

You are no longer asked for a password. If other users can read this file, PostgreSQL ignores it.

## Step 2: Make a dump

```bash
mkdir -p ~/backup
cd ~/backup
pg_dump -h localhost -U shop_user -d shop -Fc -f shop.dump
echo "Exit code: $?"
ls -lh shop.dump
```

`-Fc` is the **custom format**: compressed, and flexible when you restore. The exit code `0` means success. The dump shows the database as it was at the moment when `pg_dump` started. Other people can keep working meanwhile.

If you see `permission denied for table ...`, that table belongs to another role. A role can dump only what it can read.

## Step 3: Look inside

```bash
pg_restore -l shop.dump | grep -E "TABLE|VIEW|SCHEMA"
```

`-l` lists the contents and changes nothing. You see each table twice: once for its definition (`TABLE`), and once for its rows (`TABLE DATA`).

## Step 4: Restore into a new database

Never test a restore on the original. Create an empty database, and restore into it:

```bash
sudo -iu postgres createdb -O shop_user shop_restored
pg_restore -h localhost -U shop_user -d shop_restored --exit-on-error shop.dump
echo "Exit code: $?"
```

Without `--exit-on-error`, `pg_restore` continues after an error, and you can miss it among other messages.

## Step 5: Prove that it is complete

```bash
for db in shop shop_restored; do
    echo "== $db"
    psql -h localhost -U shop_user -d "$db" -At <<'SQL'
SELECT 'orders', count(*) FROM public.orders
UNION ALL SELECT 'authors', count(*) FROM library.authors
UNION ALL SELECT 'books',   count(*) FROM library.books
UNION ALL SELECT 'loans',   count(*) FROM library.loans;
SQL
done
```

Both lists should be the same:

```text
orders|100000
authors|4
books|5
loans|5
```

Equal counts are a good first check. For important data, also compare a sum, such as `sum(amount)`, and let the application read from the copy.

A restored database has no statistics for the query planner yet, so its queries can be slow at first. Collect them:

```bash
sudo -iu postgres vacuumdb --analyze-only -d shop_restored
```

## Step 6: See what is missing

```bash
psql -h localhost -U shop_user -d shop          -c "SHOW search_path"
psql -h localhost -U shop_user -d shop_restored -c "SHOW search_path"
```

The first shows `library, public`. The second shows the normal value `"$user", public`, so `SELECT * FROM books` fails in the copy, although the table is there. Such settings belong to the database and the role, and a plain dump of one database doesn't restore them.

Roles are missing too. They belong to the whole server, not to one database. Here, the restore worked because `reporting` already exists on this server. On a new server it would fail. So always save the roles as well:

```bash
( umask 077; sudo -iu postgres pg_dumpall --globals-only > globals.sql )
grep -c "CREATE ROLE" globals.sql
```

Protect this file, because it contains the password hashes.

## Step 7: Rescue one table

Now make the classic mistake, a `DELETE` without `WHERE`:

```bash
psql -h localhost -U shop_user -d shop -c "DELETE FROM library.loans"
```

`DELETE 5`. The rows are gone, but you have the dump. Restore only the **data** of this one table:

```bash
pg_restore -h localhost -U shop_user -d shop --exit-on-error \
    --data-only -n library -t loans shop.dump
psql -h localhost -U shop_user -d shop -c "SELECT count(*) FROM library.loans"
```

The five loans are back. Loans that people made **after** the dump would be lost. That is the limit of this kind of backup. In stage 7 you learn a method that can go back to any moment.

> Use `--data-only` for this. `-t` alone restores a dropped table **without** its primary key, foreign keys, and identity column. To bring back a whole table, restore the complete dump into a separate database, and copy from there.

## Step 8: Clean up

> **Warning:** `dropdb` deletes the whole database at once. Check the name before you press Enter.

```bash
sudo -iu postgres dropdb shop_restored
```

Keep `shop` for stage 3.

## What you learned

- `pg_dump -Fc` makes a consistent copy while others work, and `pg_restore` brings it back.
- A dump of one database has no roles. Use `pg_dumpall --globals-only` for them.
- A restore test means: restore elsewhere, check the exit code, and compare the data.

## Exercise

Do it again without help, which is part of the check at the end of [stage 2](../../../learning-paths/postgresql-dba.md#stage-2-postgresql-basics). Then make a plain SQL dump with `-Fp`, and open it with `less`. Which program do you need to restore this one, and why isn't it `pg_restore`?

## Next steps

- Next stage: [Stage 3: How PostgreSQL works](README.md#stage-3-how-postgresql-works)
- Understand what this backup can and can't do: [Logical backups](../../explanations/postgresql/logical-backups.md)
- Do it at work: [Back up and restore one database](../../how-to/postgresql/back-up-and-restore-one-database.md)
- All tutorials for this stage: [Stage 2: PostgreSQL basics](README.md#stage-2-postgresql-basics)
- Learning path: [PostgreSQL DBA](../../../learning-paths/postgresql-dba.md#stage-2-postgresql-basics), stage 2

## Sources

- [SQL dump](https://www.postgresql.org/docs/18/backup-dump.html)
- [pg_dump](https://www.postgresql.org/docs/18/app-pgdump.html), [pg_restore](https://www.postgresql.org/docs/18/app-pgrestore.html), [The password file](https://www.postgresql.org/docs/18/libpq-pgpass.html)
