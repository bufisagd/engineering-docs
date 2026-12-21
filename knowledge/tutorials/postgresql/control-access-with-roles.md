---
description: Create a read-only role in PostgreSQL 18, and see how privileges and pg_hba.conf work together.
owner: Claude
status: draft
level: beginner
topics: [postgresql, security]
last_reviewed:
---

# Control access with roles

A person who writes reports must read data, but never change it. In this tutorial you build that access step by step, and read the error at each step. You will see these errors again in your work, so it pays to know what each one means.

> **Status: draft.** All SQL was run in December 2026 on PostgreSQL 18.7, on Ubuntu. The full sequence has not yet been run on RHEL.

## What you will have at the end

- A group role `reporting` that may read the library
- A person, `dewi`, who gets access through the group

Allow about 35 minutes.

## Prerequisites

- [Query data](query-data.md), with the schema `library`

You need two terminals. **Admin** is connected as the superuser, and **Dewi** plays the user.

## Step 1: Create a group and a person

In the admin terminal:

```bash
sudo -iu postgres psql -d shop
```

```sql
CREATE ROLE reporting NOLOGIN;
CREATE ROLE dewi LOGIN IN ROLE reporting;
```

Give Dewi a password. `\password` asks for it, so it doesn't end up in a log:

```text
\password dewi
```

PostgreSQL has only one kind of account, the **role**. A role with `LOGIN` is a user. A role without it works as a group. You give rights to the group, and people come and go.

## Step 2: Log in as Dewi

In the second terminal, first try without a host:

```bash
psql -U dewi -d shop
```

```text
FATAL:  Peer authentication failed for user "dewi"
```

Without `-h`, the connection uses the local socket. The file `pg_hba.conf` says `peer` for this case: your Linux user must have the same name as the role. Now use the network:

```bash
psql -h localhost -U dewi -d shop
```

Enter the password, and you are in. Look at the rules in the **admin** terminal:

```sql
SELECT rule_number, type, database, user_name, address, auth_method
FROM pg_hba_file_rules;
```

PostgreSQL reads these from top to bottom, and uses the **first** rule that matches.

## Step 3: Read the first error

As **Dewi**:

```sql
SELECT count(*) FROM library.books;
```

```text
ERROR:  permission denied for schema library
```

Logging in and reading are separate. Entering the building doesn't open every room. As **admin**, open the schema:

```sql
GRANT USAGE ON SCHEMA library TO reporting;
```

As **Dewi**, run the query again:

```text
ERROR:  permission denied for table books
```

That is progress: a different error. `USAGE` lets Dewi see what is in the schema, but each table has its own rights. As **admin**:

```sql
GRANT SELECT ON ALL TABLES IN SCHEMA library TO reporting;
```

As **Dewi**:

```sql
SELECT count(*) FROM library.books;
DELETE FROM library.books;
```

The count is `5`, and the delete fails with `permission denied for table books`. This is the access you wanted.

## Step 4: Find the trap with new tables

As **admin**, create a table in the name of the application's role. `SET ROLE` makes you act as `shop_user`:

```sql
SET ROLE shop_user;
CREATE TABLE library.members (name text);
RESET ROLE;
```

As **Dewi**:

```sql
SELECT count(*) FROM library.members;
```

`permission denied` again. `ON ALL TABLES` means all tables that exist **now**. For future tables, change the default. As **admin**:

```sql
ALTER DEFAULT PRIVILEGES FOR ROLE shop_user IN SCHEMA library
    GRANT SELECT ON TABLES TO reporting;
```

`FOR ROLE shop_user` is important: the default applies only to tables that this role creates. Test it with a new table:

```sql
SET ROLE shop_user;
CREATE TABLE library.shelves (name text);
RESET ROLE;
```

**Dewi** can now read `library.shelves`, but still not `library.members`, because the default doesn't change old tables. Grant again for those:

```sql
GRANT SELECT ON ALL TABLES IN SCHEMA library TO reporting;
```

## Step 5: Check the rights

Don't guess who may do what. As **admin**, ask:

```sql
SELECT has_table_privilege('dewi', 'library.books', 'SELECT') AS can_read,
       has_table_privilege('dewi', 'library.books', 'DELETE') AS can_delete;
```

The answer is `t` and `f`, for true and false. `\dp` shows the rights of a table:

```text
\dp library.books
```

```text
 library | books | table | shop_user=arwdDxtm/shop_user+|
         |       |       | reporting=r/shop_user        |
```

Read `reporting=r/shop_user` as "`reporting` may read (`r`), granted by `shop_user`". The owner has all letters.

## Step 6: Try to remove the group

```sql
DROP ROLE reporting;
```

This fails, and lists every right that depends on the role. You would have to remove them first, with `REASSIGN OWNED` and `DROP OWNED`. Keep the roles, because the next tutorial needs them. Remove only the two test tables:

```sql
DROP TABLE library.members, library.shelves;
```

## What you learned

- A user needs three things: a rule in `pg_hba.conf`, `USAGE` on the schema, and a right on the table.
- The text of the error tells you which one is missing.
- `GRANT ... ON ALL TABLES` covers today's tables. `ALTER DEFAULT PRIVILEGES` covers tomorrow's.

## Exercise

Create a role `clerk` that may read all of `library`, and add and change loans, but not delete them. Hint: to insert into a table with an identity column, no extra right is needed. Prove each rule with one query that works and one that fails.

## Next steps

- Next tutorial: [Back up and restore a database](back-up-and-restore-a-database.md)
- Understand the model: [Roles and access](../../explanations/postgresql/roles-and-access.md)
- Do it at work: [Create a read-only role](../../how-to/postgresql/create-a-read-only-role.md)
- Look up a right or a rule: [Privileges and authentication](../../references/postgresql/privileges-and-authentication.md)
- All tutorials for this stage: [Stage 2: PostgreSQL basics](README.md#stage-2-postgresql-basics)
- Learning path: [PostgreSQL DBA](../../../learning-paths/postgresql-dba.md#stage-2-postgresql-basics), stage 2

## Sources

- [Database roles](https://www.postgresql.org/docs/18/user-manag.html), [Privileges](https://www.postgresql.org/docs/18/ddl-priv.html)
- [The pg_hba.conf file](https://www.postgresql.org/docs/18/auth-pg-hba-conf.html)
