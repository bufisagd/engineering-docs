---
description: Hash passwords and encrypt a column with pgcrypto in PostgreSQL 18, and see where the key can leak.
owner: Claude
status: draft
level: intermediate
topics: [postgresql, security]
last_reviewed:
---

# Encrypt a column

In this tutorial you store passwords and card numbers so that a stolen table is worth little. Then you look for the weak point yourself: the key.

> **Status: draft.** The SQL was tested in December 2026 on PostgreSQL 18.7 on Ubuntu. Not yet run on RHEL. Use a disposable machine, not a production server.

Allow about 30 minutes.

## What you will have at the end

- Passwords that can be checked but not read
- An encrypted column
- A leaked key in a server log, and a reason to be careful

## Prerequisites

- The server and the `shop` database from [stage 1](README.md#stage-1-linux-and-installation)

Use only invented data, never real card numbers.

## Step 1: Install pgcrypto

`pgcrypto` is part of the package `postgresql18-contrib`, which you installed in stage 1. Turn it on in your database:

```bash
psql -h localhost -U shop_user -d shop
```

```sql
CREATE EXTENSION pgcrypto;
```

`shop_user` can do this because it owns the database, and the extension is marked as trusted.

## Step 2: Hash a password

A hash works in one direction only. That is what you want for passwords:

```sql
CREATE TABLE customers (
    name          text PRIMARY KEY,
    password_hash text NOT NULL,
    card          bytea
);
INSERT INTO customers (name, password_hash)
VALUES ('Ana', crypt('blue-river', gen_salt('bf', 12))),
       ('Budi', crypt('blue-river', gen_salt('bf', 12)));
SELECT name, password_hash FROM customers;
```

Both use the same password, but the hashes differ. The **salt** makes each one unique, so an attacker can't compare them.

Now check a login, once right and once wrong:

```sql
SELECT password_hash = crypt('blue-river', password_hash) AS login_ok FROM customers WHERE name = 'Ana';
SELECT password_hash = crypt('red-river', password_hash) AS login_ok FROM customers WHERE name = 'Ana';
```

You get `t`, then `f`. The number `12` makes the calculation slow on purpose, so that guessing millions of passwords takes too long.

## Step 3: Encrypt a card number

You need to read this value again, so a hash doesn't work:

```sql
UPDATE customers
SET card = pgp_sym_encrypt('0000-1111-2222', 'my-practice-key', 'cipher-algo=aes256')
WHERE name = 'Ana';

SELECT name, left(card::text, 30) AS stored FROM customers WHERE name = 'Ana';
SELECT pgp_sym_decrypt(card, 'my-practice-key') FROM customers WHERE name = 'Ana';
SELECT pgp_sym_decrypt(card, 'another-key') FROM customers WHERE name = 'Ana';
```

With the wrong key, you get `Wrong key or corrupt data`. If you lose the key, the data is lost too. Nobody can help you.

## Step 4: See what you gave up

Try to find a card number:

```sql
SELECT name FROM customers
WHERE card = pgp_sym_encrypt('0000-1111-2222', 'my-practice-key', 'cipher-algo=aes256');
```

No rows. The result of the encryption is different every time, so you can't search for it, and an index doesn't help.

## Step 5: Find the leak

Turn on logging of slow statements, for this step only with the limit 0, which means everything. In a second terminal:

```bash
sudo -iu postgres psql -c "ALTER SYSTEM SET log_min_duration_statement = 0" -c "SELECT pg_reload_conf()"
```

In `psql`, read the card number once more with `pgp_sym_decrypt`, as in step 3. Then:

```bash
sudo sh -c 'grep -h "my-practice-key" /var/lib/pgsql/18/data/log/*.log | tail -n 3'
sudo -iu postgres psql -c "ALTER SYSTEM RESET log_min_duration_statement" -c "SELECT pg_reload_conf()"
```

There is your key, in clear text, in a file that is copied to monitoring systems and backups. This isn't an error of `pgcrypto`. Whatever you send to the server, the server knows.

That is why sensitive columns are better encrypted **in the application**. Then neither the key nor the clear text reaches the database.

## Step 6: Clean up

```sql
DROP TABLE customers;
DROP EXTENSION pgcrypto;
```

## What you learned

- Hash passwords, and encrypt only what you have to read again.
- Encryption costs you search and sorting.
- `pgcrypto` protects a stolen table or dump. It doesn't protect against the server itself.

## Exercise

Dump the database before you clean up, and search the dump for `0000-1111-2222` and for your key. What does a thief of the backup get? And a thief of the server log?

## Next steps

- Check a whole server: [Harden a server](../../how-to/postgresql/harden-a-server.md). It is the first topic of this stage, and a good last exercise.
- Understand it: [Where encryption helps](../../explanations/postgresql/security-layers.md#where-encryption-helps)
- Look up a function: [Security settings](../../references/postgresql/security-settings.md#pgcrypto-functions)
- All tutorials for this stage: [Stage 4: Security](README.md#stage-4-security)
- Learning path: [PostgreSQL DBA](../../../learning-paths/postgresql-dba.md#stage-4-security), stage 4

## Sources

- [pgcrypto](https://www.postgresql.org/docs/18/pgcrypto.html)
- [Encryption options](https://www.postgresql.org/docs/18/encryption-options.html)
