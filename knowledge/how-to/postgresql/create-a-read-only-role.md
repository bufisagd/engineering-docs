---
description: Give a person or a tool read-only access to one schema in PostgreSQL 18, including tables that are created later.
owner: Claude
status: draft
level: beginner
topics: [postgresql, security]
last_reviewed:
---

# Create a read-only role

**Use case:** a colleague, a dashboard, or a reporting tool must read data, and must not change it.

**Outcome:** a login that can read all current and future tables of one schema, and nothing else.

> **Status: draft.** All SQL was tested in December 2026 on PostgreSQL 18.7. Validate on a test system before production use.

## Scope and prerequisites

- A superuser, or the owner of the tables plus the right to create roles
- Approval from the owner of the data. Reading can be sensitive too.

The examples use the database `shop`, the schema `library`, the group `app_read`, and the login `report_tool`.

## 1. Find out who creates the tables

You need this for step 3. Connect to the right database, then:

```sql
SELECT pg_get_userbyid(c.relowner) AS owner, count(*)
FROM pg_class AS c
JOIN pg_namespace AS n ON n.oid = c.relnamespace
WHERE n.nspname = 'library' AND c.relkind IN ('r', 'p', 'v', 'm')
GROUP BY 1;
```

If there are several owners, repeat the `ALTER DEFAULT PRIVILEGES` command in step 3 for each.

## 2. Create the group and the login

```sql
CREATE ROLE app_read NOLOGIN;
CREATE ROLE report_tool LOGIN CONNECTION LIMIT 5;
GRANT app_read TO report_tool;
```

Set the password in `psql` with `\password report_tool`, so that it isn't written to a log. The connection limit stops a badly configured tool from using up all connections.

## 3. Grant read access

```sql
GRANT CONNECT ON DATABASE shop TO app_read;
GRANT USAGE ON SCHEMA library TO app_read;
GRANT SELECT ON ALL TABLES IN SCHEMA library TO app_read;

ALTER DEFAULT PRIVILEGES FOR ROLE shop_user IN SCHEMA library
    GRANT SELECT ON TABLES TO app_read;
```

`ALL TABLES` includes views, but only those that exist now. The last command covers future tables that `shop_user` creates.

## 4. Protect the server

```sql
ALTER ROLE report_tool SET statement_timeout = '5min';
```

This stops very long queries. The user can change this setting, so it protects against accidents, not against bad intent. The same is true for `default_transaction_read_only`. Only missing privileges really prevent changes.

## 5. Validate

Both queries must return **no rows**. The first lists tables that the role can't read:

```sql
SELECT c.oid::regclass AS cannot_read
FROM pg_class AS c
JOIN pg_namespace AS n ON n.oid = c.relnamespace
WHERE n.nspname = 'library' AND c.relkind IN ('r', 'p', 'v', 'm')
  AND NOT has_table_privilege('report_tool', c.oid, 'SELECT');
```

The second lists tables that it can change:

```sql
SELECT c.oid::regclass AS can_change
FROM pg_class AS c
JOIN pg_namespace AS n ON n.oid = c.relnamespace
WHERE n.nspname = 'library' AND c.relkind IN ('r', 'p')
  AND has_table_privilege('report_tool', c.oid, 'INSERT, UPDATE, DELETE, TRUNCATE');
```

Then log in as `report_tool` and run one real query. If you can't connect, see [Allow a client to connect](allow-a-client-to-connect.md).

## Remove it again

```sql
ALTER DEFAULT PRIVILEGES FOR ROLE shop_user IN SCHEMA library
    REVOKE SELECT ON TABLES FROM app_read;
DROP OWNED BY app_read;
DROP OWNED BY report_tool;
DROP ROLE report_tool, app_read;
```

> **Warning:** `DROP OWNED` removes the role's privileges in this database, **and drops every object that the role owns**. A read-only role should own nothing. Check with `\dt *.*` first, and repeat it in each database where the role has privileges.

## Risks and recovery notes

- Is every database and every schema allowed? Then `GRANT pg_read_all_data TO report_tool` is enough. It is much broader, so use it with care.
- A read-only query can still slow down the server. For heavy reports, use a standby.
- To hide some columns or rows, grant access to a view instead of the table.

## Related

- [Roles and access](../../explanations/postgresql/roles-and-access.md)
- [Privileges and authentication](../../references/postgresql/privileges-and-authentication.md)
- [Predefined roles](https://www.postgresql.org/docs/18/predefined-roles.html)
