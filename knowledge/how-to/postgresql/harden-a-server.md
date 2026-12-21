---
description: Find and close unnecessary access on a PostgreSQL 18 server: superusers, broad pg_hba.conf rules, public privileges, logging, and updates.
owner: Claude
status: draft
level: intermediate
topics: [postgresql, security, rhel]
last_reviewed:
---

# Harden a server

**Use case:** a server goes into production, or an audit is coming, or nobody has looked at its security for a while.

**Outcome:** a list of open doors, each one closed or accepted in writing.

> **Status: draft.** The SQL was tested in December 2026 on PostgreSQL 18.7. The commands for packages and the firewall are for RHEL and have not yet been run there. Validate on a test system before production use.

## Scope and prerequisites

- A superuser connection, and `sudo` on the server
- The owners of the applications. **Every step can lock someone out**, so change one thing at a time, and test.

This guide covers the most common problems. For a complete list, use the [CIS PostgreSQL Benchmark](https://www.cisecurity.org/benchmark/postgresql).

## 1. Who has too much power?

```sql
SELECT r.rolname, r.rolcanlogin AS login, r.rolsuper AS super,
       r.rolcreaterole AS create_role, r.rolbypassrls AS bypass_rls,
       r.rolreplication AS replication
FROM pg_roles AS r
WHERE (r.rolsuper OR r.rolcreaterole OR r.rolbypassrls OR r.rolreplication)
  AND r.rolname !~ '^pg_';

SELECT g.rolname AS powerful_group, m.rolname AS member
FROM pg_auth_members AS a
JOIN pg_roles AS g ON g.oid = a.roleid
JOIN pg_roles AS m ON m.oid = a.member
WHERE g.rolname IN ('pg_read_all_data', 'pg_write_all_data', 'pg_read_server_files',
                    'pg_write_server_files', 'pg_execute_server_program');
```

| Finding | Action |
|---|---|
| An application is a superuser | Find out which privileges it needs, grant them, then `ALTER ROLE <role> NOSUPERUSER;` |
| Several people share one account | Create one role for each person |
| Someone who left can still log in | `ALTER ROLE <role> NOLOGIN;` at once. Drop the role later. |

## 2. Who can connect, and from where?

```sql
SELECT rule_number, type, database, user_name, address, netmask, auth_method
FROM pg_hba_file_rules
WHERE auth_method IN ('trust', 'password', 'md5', 'ident')
   OR address IN ('all', '0.0.0.0', '::')
   OR (type = 'host' AND address NOT IN ('127.0.0.1', '::1'));
```

| Finding | Action |
|---|---|
| `trust` | Replace it with `scram-sha-256`, or `peer` for `local` |
| `md5` or `password` | [Replace MD5 passwords](replace-md5-passwords.md) |
| `0.0.0.0`, `::`, or `all` | Replace it with the addresses that are needed: [Allow a client to connect](allow-a-client-to-connect.md) |
| `host` from another machine | [Require encrypted connections](require-encrypted-connections.md) |

Superusers shouldn't connect over the network at all. This line **above** the other `host` lines makes sure of it:

```text
host    all    postgres    all    reject
```

Then check from outside that the port is reachable only for the machines that need it:

```bash
sudo firewall-cmd --list-all
sudo ss -ltnp 'sport = :5432'
```

## 3. What may everyone do?

Databases that were upgraded from version 14 or older may still let everyone create tables in `public`. An attacker can use this to put a false table or function in the search path. Check it in each database:

```sql
SELECT has_schema_privilege('public', 'public', 'CREATE') AS everyone_can_create;
```

If it is `t`:

```sql
REVOKE CREATE ON SCHEMA public FROM PUBLIC;
```

Everyone can also connect to every database by default. To limit it, first grant `CONNECT` to the roles that need it, then:

```sql
REVOKE CONNECT, TEMPORARY ON DATABASE shop FROM PUBLIC;
```

Finally, look for tables that everyone can use. Extensions add some harmless views:

```sql
SELECT c.oid::regclass AS table_name, a.privilege_type
FROM pg_class AS c
CROSS JOIN LATERAL aclexplode(c.relacl) AS a
WHERE a.grantee = 0
  AND c.relnamespace NOT IN ('pg_catalog'::regnamespace, 'information_schema'::regnamespace);
```

## 4. Would you notice an attack?

```sql
ALTER SYSTEM SET log_connections = 'authentication,authorization';
ALTER SYSTEM SET log_disconnections = on;
ALTER SYSTEM SET log_statement = 'ddl';
ALTER SYSTEM SET log_line_prefix = '%m [%p] %q%u@%d %h ';
SELECT pg_reload_conf();
```

The list of values for `log_connections` is new in version 18. Older versions only know `on` and `off`.

If applications open thousands of short connections, this fills the log. Then use a connection pooler, or log only `authorization`. Send the logs to another machine, because an attacker on this one can delete them.

> **Warning:** from now on, `ALTER ROLE ... PASSWORD` is logged with the password. Use `\password` in `psql`.

## 5. Is the software up to date?

```bash
sudo -iu postgres psql -c "SELECT version()"
sudo dnf check-update 'postgresql18*' openssl
```

Compare the version with the [current minor versions](https://www.postgresql.org/support/versioning/). A minor update needs only new packages and a restart, without a dump. Plan it within a few weeks, or within days for a serious hole.

## 6. Are the files protected?

```bash
sudo find /var/lib/pgsql/18/data -maxdepth 0 -perm /027 -print
sudo find /var/lib/pgsql /home -name .pgpass -perm /077 -print 2>/dev/null
getenforce
```

The first two must print nothing, and the last one `Enforcing`. Check your backup directory in the same way.

## 7. Validate

- Every application still works. Read the server log for `FATAL` and `permission denied`.
- Test what must **not** work: connect from a machine without access, and as `postgres` over the network.
- Write down what you accepted, who decided it, and when you check again.

## Risks and recovery notes

- Keep one superuser session open while you change `pg_hba.conf` or `postgres`. A local `peer` rule for `postgres` is your way back in.
- `REVOKE ... FROM PUBLIC` can break roles that nobody knew about. Do it on a test system first.

## Related

- [How a PostgreSQL server is protected](../../explanations/postgresql/security-layers.md)
- [Privileges and authentication](../../references/postgresql/privileges-and-authentication.md), [Security settings](../../references/postgresql/security-settings.md)
