---
description: How PostgreSQL 18 decides who may connect and what they may do: pg_hba.conf, roles, privileges, and ownership.
owner: Claude
status: draft
level: beginner
topics: [postgresql, security]
last_reviewed:
---

# Roles and access in PostgreSQL

PostgreSQL asks two separate questions about every user: **may you come in?** and **may you do this?** Different things answer them. Most access problems become simple as soon as you know which of the two said no.

> **Status: draft.** The behavior was checked on PostgreSQL 18.7. Not yet reviewed by a second person.

## Two questions

```mermaid
flowchart LR
    U[Client] --> A{pg_hba.conf: may you connect?}
    A -->|no| X[FATAL error]
    A -->|yes| B{Privileges: may you do this?}
    B -->|no| Y[permission denied]
    B -->|yes| Z[Result]
```

| | Authentication | Authorization |
|---|---|---|
| Question | Who are you, and may you connect? | What may you do? |
| Decided by | The file `pg_hba.conf`, and your password | `GRANT` and `REVOKE` |
| Error | `FATAL`, and no connection | `permission denied for ...` |
| Changed with | An editor, then a reload | SQL, and it works at once |

## May you connect?

Each line of `pg_hba.conf` says: for this kind of connection, database, role, and address, use this method. PostgreSQL reads from the top, and **the first line that matches decides**. It doesn't try the next one if the password is wrong. So a broad line at the top hides everything below it, and a special rule for one person must stand above the general one.

If no line matches, the answer is no.

For passwords, the normal method is `scram-sha-256`. For administration on the server itself, `peer` lets Linux say who you are, without a password. And `trust` asks for no proof at all, so it has no place on a shared server. The other methods are in the [reference](../../references/postgresql/privileges-and-authentication.md#pg_hbaconf).

## One kind of account: the role

PostgreSQL has no separate users and groups. Both are **roles**. A role that may log in is what we call a user. A role with members is what we call a group.

Give privileges to groups, not to people. When someone leaves, you remove one membership instead of searching through every table.

Some roles are ready-made. For example, a member of `pg_read_all_data` can read all tables in all databases, and a member of `pg_monitor` can read statistics. They are convenient, and broad, so think before you use the first one.

## Privileges come in layers

To read one table, you need all of these:

1. `CONNECT` on the database. Everyone has it by default.
2. `USAGE` on the schema.
3. `SELECT` on the table.

The error names the layer that is missing. `permission denied for schema library` is about the second, and `permission denied for table books` about the third.

A privilege can come from three places: you got it directly, a group of yours has it, or `PUBLIC` has it, which means everyone. This is why `REVOKE` sometimes seems to do nothing: you took away one of the three, and another is still there.

## Owners and superusers

The **owner** of an object can do everything with it, including dropping it. You can't grant "may drop this table" or "may add a column". You get these only as the owner, or as a member of the owning role. Therefore, a good application setup has at least two roles: one that owns the tables and is used for changes to them, and one that the application uses every day.

A **superuser** skips all checks, except `pg_hba.conf`. An application that connects as a superuser turns a small bug into a disaster. It can even run programs on the server.

## Tomorrow's tables

`GRANT SELECT ON ALL TABLES` is an action, not a rule. It covers the tables of today. A table made tomorrow has no privileges for others, and the report breaks after the next release.

`ALTER DEFAULT PRIVILEGES` is the rule for new objects. It has a trap: it belongs to **the role that creates** the object. If you set it for `postgres`, and `shop_user` creates the table, nothing happens. Always name the creator with `FOR ROLE`.

## Common misunderstandings

- **"Permission denied, so the password is wrong."** No. A wrong password gives `password authentication failed`, and you never get in.
- **"I will add `trust` for a moment, to test."** Temporary rules are forgotten, and an open database is found quickly. Read the server log instead: it says which rule was used.
- **"Everyone can create tables in `public`."** That was true until version 14. Since version 15, only the owner of the database can, in newly created databases. A database that was upgraded from an older version can still be open.

## Related

- Try it: [Control access with roles](../../tutorials/postgresql/control-access-with-roles.md)
- Do it at work: [Create a read-only role](../../how-to/postgresql/create-a-read-only-role.md), [Allow a client to connect](../../how-to/postgresql/allow-a-client-to-connect.md)
- Look it up: [Privileges and authentication](../../references/postgresql/privileges-and-authentication.md)
- Go deeper: [How a PostgreSQL server is protected](security-layers.md) (intermediate)

## Sources

- [Client authentication](https://www.postgresql.org/docs/18/client-authentication.html)
- [Privileges](https://www.postgresql.org/docs/18/ddl-priv.html), [Predefined roles](https://www.postgresql.org/docs/18/predefined-roles.html)
- [ALTER DEFAULT PRIVILEGES](https://www.postgresql.org/docs/18/sql-alterdefaultprivileges.html)
