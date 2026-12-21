---
description: Move the roles of a PostgreSQL 18 server from MD5 to SCRAM passwords without locking anyone out.
owner: Claude
status: draft
level: intermediate
topics: [postgresql, security]
last_reviewed:
---

# Replace MD5 passwords

**Use case:** a server that was upgraded over the years still has MD5 passwords. Version 18 warns about them, and a later version will remove them.

**Outcome:** all passwords are stored with SCRAM, and `pg_hba.conf` accepts nothing weaker.

> **Status: draft.** The SQL was tested in December 2026 on PostgreSQL 18.7. Validate on a test system before production use.

## Scope and prerequisites

- A superuser connection
- Someone who can change the password in each application
- Drivers that know SCRAM. All current ones do. Very old ones fail with `authentication method 10 not supported`.

A hash can't be converted. **Each password must be set again**, but it may stay the same.

## 1. Find the roles

```sql
SELECT rolname, rolcanlogin
FROM pg_authid
WHERE rolpassword LIKE 'md5%'
ORDER BY rolname;
```

No rows? Continue with step 4.

## 2. Make sure that new passwords use SCRAM

```sql
SHOW password_encryption;
```

If it isn't `scram-sha-256`, an old setting is still there. Set it, then open a new session:

```sql
ALTER SYSTEM SET password_encryption = 'scram-sha-256';
SELECT pg_reload_conf();
```

## 3. Set each password again

In `psql`, for one role after the other:

```text
\password app_user
```

Don't use `ALTER ROLE ... PASSWORD '...'`, because the password can then end up in the log and in the history.

**You don't need to change `pg_hba.conf` first.** The method `md5` also accepts SCRAM passwords, so both kinds work while you are on the way.

If you choose a new password, the application fails until it knows it. To avoid that, create a second role with the same group membership, move the application to it, then turn off the old one with `NOLOGIN`.

## 4. Accept only SCRAM

When step 1 returns no rows, find the old rules:

```sql
SELECT line_number, database, user_name, address, auth_method
FROM pg_hba_file_rules
WHERE auth_method IN ('md5', 'password');
```

Replace the method with `scram-sha-256`. Check and reload as in [Allow a client to connect](allow-a-client-to-connect.md#4-check-then-reload).

> **Warning:** a role that still has an MD5 password can't log in any more. The error is only `password authentication failed`, as for a wrong password.

## 5. Validate

- The queries in steps 1 and 4 return no rows.
- Each application opens a **new** connection. Existing ones prove nothing.
- The server log shows no new `password authentication failed`.

## Risks and recovery notes

- To go back, change the method in `pg_hba.conf` to `md5` and reload. The new passwords continue to work.
- Poolers such as PgBouncer keep their own list of passwords. Update it at the same time.

## Related

- [Why passwords are never stored](../../explanations/postgresql/security-layers.md#passwords-are-never-stored)
- [Official documentation: password authentication](https://www.postgresql.org/docs/18/auth-password.html)
