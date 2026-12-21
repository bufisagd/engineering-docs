---
description: Role attributes, privileges, predefined roles, pg_hba.conf fields and methods, and access errors in PostgreSQL 18.
owner: Claude
status: draft
level: beginner
topics: [postgresql, security]
last_reviewed:
---

# Privileges and authentication

**Scope:** who may connect to PostgreSQL 18, and what they may do. For the ideas, see [Roles and access](../../explanations/postgresql/roles-and-access.md). For TLS and logging, see [Security settings](security-settings.md).

> **Status: draft.** The statements and error messages were tested in December 2026 on PostgreSQL 18.7.

## Role attributes

Used in `CREATE ROLE name ...` and `ALTER ROLE name ...`.

| Attribute | Allows | Default |
|---|---|---|
| `LOGIN` | To connect | No. `CREATE USER` sets it. |
| `SUPERUSER` | Everything. Skips all privilege checks. | No |
| `CREATEDB` | To create databases | No |
| `CREATEROLE` | To create and change roles | No |
| `REPLICATION` | Replication and physical backups | No |
| `BYPASSRLS` | To ignore row level security | No |
| `CONNECTION LIMIT n` | At most `n` sessions | `-1`, no limit |
| `VALID UNTIL 'date'` | The **password** works until then | No limit |

Attributes aren't inherited by members of a group.

## Privileges

| Privilege | On | Letter | Allows |
|---|---|---|---|
| `SELECT` | Table, view, column, sequence | `r` | To read |
| `INSERT` | Table, view, column | `a` | To add rows |
| `UPDATE` | Table, view, column, sequence | `w` | To change rows |
| `DELETE` | Table, view | `d` | To delete rows |
| `TRUNCATE` | Table | `D` | To empty the table |
| `REFERENCES` | Table, column | `x` | To create a foreign key to it |
| `TRIGGER` | Table | `t` | To create a trigger |
| `MAINTAIN` | Table | `m` | `VACUUM`, `ANALYZE`, `REINDEX`, and similar |
| `USAGE` | Schema, sequence, type | `U` | To use the objects in a schema, or a sequence |
| `CREATE` | Database, schema | `C` | To create schemas, or objects in a schema |
| `CONNECT` | Database | `c` | To connect |
| `TEMPORARY` | Database | `T` | To create temporary tables |
| `EXECUTE` | Function | `X` | To call it |

`\dp` shows them as `role=letters/grantor`. An empty name before `=` means `PUBLIC`. An empty column means the defaults: only the owner has access to a table.

**What everyone has by default:** `CONNECT` and `TEMPORARY` on each database, and `EXECUTE` on new functions. Since PostgreSQL 15, no longer `CREATE` in the schema `public` of new databases.

**Only owners, their members, and superusers can** alter or drop an object.

## Statements

| Statement | Effect |
|---|---|
| `GRANT SELECT ON library.books TO app_read;` | One table |
| `GRANT SELECT ON ALL TABLES IN SCHEMA library TO app_read;` | All tables that exist **now** |
| `GRANT USAGE ON SCHEMA library TO app_read;` | Needed for all objects in the schema |
| `GRANT app_read TO dewi;` | Membership in a group |
| `REVOKE app_read FROM dewi;` | Ends the membership |
| `REVOKE CONNECT ON DATABASE shop FROM PUBLIC;` | Only roles with their own privilege can connect |
| `ALTER DEFAULT PRIVILEGES FOR ROLE shop_user IN SCHEMA library GRANT SELECT ON TABLES TO app_read;` | Tables that `shop_user` creates **later** |
| `ALTER TABLE t OWNER TO shop_user;` | Changes the owner |
| `REASSIGN OWNED BY old TO new;` | Changes the owner of everything in this database |
| `DROP OWNED BY old;` | Removes the privileges, **and drops owned objects**, in this database |

An identity column needs no privilege on its sequence. A `serial` column needs `USAGE` on it.

## Predefined roles

| Role | Allows |
|---|---|
| `pg_read_all_data` | To read all tables, in all databases |
| `pg_write_all_data` | To change data in all tables. Not to read them. |
| `pg_monitor` | To read statistics and settings, for monitoring tools |
| `pg_signal_backend` | To cancel or end sessions of others, but not of superusers |
| `pg_maintain` | `VACUUM`, `ANALYZE`, and similar, on all tables |
| `pg_checkpoint` | To run `CHECKPOINT` |
| `pg_read_server_files`, `pg_write_server_files`, `pg_execute_server_program` | Access to files and programs on the server. **Almost the same as a superuser.** |

## Check access

| Question | Command |
|---|---|
| Which roles exist, and in which groups? | `\du` and `\drg` |
| Who can use this table? | `\dp library.books` |
| Which defaults are set? | `\ddp` |
| May this role read this table? | `SELECT has_table_privilege('dewi', 'library.books', 'SELECT');` |
| Who am I? | `SELECT session_user, current_user;` |
| Test as another role | `SET ROLE dewi;`, then `RESET ROLE;` |

## pg_hba.conf

```text
# TYPE   DATABASE  USER       ADDRESS          METHOD
local    all       postgres                    peer
hostssl  shop      shop_user  192.0.2.25/32    scram-sha-256
```

The first matching line decides. If none matches, the connection is refused.

| Field | Values |
|---|---|
| Type | `local` (socket), `host` (network), `hostssl` (only with TLS), `hostnossl` (only without) |
| Database | A name, a list with commas, `all`, `sameuser`, `replication` |
| User | A name, a list, `all`, or `+group` for the members of a group |
| Address | `192.0.2.25/32` (one address), `192.0.2.0/24` (a network), `samenet`, a host name |

`all` doesn't include `replication`. That needs its own line.

| Method | Meaning |
|---|---|
| `scram-sha-256` | Password. The recommended one. |
| `peer` | The Linux user must match the role. Only `local`. |
| `cert` | Client certificate. Only `hostssl`. |
| `ldap`, `gss` | An external directory, Kerberos |
| `md5` | Old password method. Deprecated. |
| `reject` | Always refuses |
| `trust` | Accepts anyone, without a password. Never on a network. |

| Task | Command |
|---|---|
| Find the file | `SHOW hba_file;` |
| Check the rules in the file | `SELECT * FROM pg_hba_file_rules WHERE error IS NOT NULL;` |
| Apply changes | `SELECT pg_reload_conf();` |

## Errors

| Error | Meaning |
|---|---|
| `no pg_hba.conf entry for host` | No line matches this address, role, and database |
| `password authentication failed` | Wrong password, no such role, no password set, or expired |
| `Peer authentication failed` | The Linux user and the role have different names |
| `role "x" is not permitted to log in` | The role has no `LOGIN` |
| `permission denied for database` | `CONNECT` or `CREATE` is missing |
| `permission denied for schema` | `USAGE` or `CREATE` is missing |
| `permission denied for table` | `SELECT` or another privilege on the table is missing |
| `must be owner of table` | Only the owner can do this |
| `role "x" cannot be dropped because some objects depend on it` | Use `REASSIGN OWNED`, then `DROP OWNED`, in every database |

## Sources

- [CREATE ROLE](https://www.postgresql.org/docs/18/sql-createrole.html), [GRANT](https://www.postgresql.org/docs/18/sql-grant.html)
- [Privileges](https://www.postgresql.org/docs/18/ddl-priv.html), [Predefined roles](https://www.postgresql.org/docs/18/predefined-roles.html)
- [The pg_hba.conf file](https://www.postgresql.org/docs/18/auth-pg-hba-conf.html)
