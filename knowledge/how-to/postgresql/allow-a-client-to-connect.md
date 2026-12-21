---
description: Add a rule to pg_hba.conf in PostgreSQL 18 so that one role can connect from one address, and check it before it takes effect.
owner: Claude
status: draft
level: beginner
topics: [postgresql, security, configuration]
last_reviewed:
---

# Allow a client to connect

**Use case:** an application or a person gets `no pg_hba.conf entry for host ...`, or needs access from a new address.

**Outcome:** exactly this role can reach exactly this database from this address, and no one else is affected.

> **Status: draft.** The rules, the check, and the error messages were tested in December 2026 on PostgreSQL 18.7. The paths are for RHEL and have not yet been run there. For production, follow your team's approved procedure, such as [Install PostgreSQL on RHEL](../../../runbook/procedures/postgresql-install-on-rhel.md).

## Scope and prerequisites

- `sudo` on the server, and a superuser connection
- PostgreSQL already listens on the network, and the firewall lets the client through. If not, follow step 7 of [Install PostgreSQL on RHEL](../../../runbook/procedures/postgresql-install-on-rhel.md#7-allow-the-application-network). It needs a restart.
- The role, the database, and the address of the client. Approval for the access.

The examples use the role `report_tool`, the database `shop`, and the client `192.0.2.25`.

## 1. Make sure that a rule is missing

This guide solves only `no pg_hba.conf entry for host`. For any other message, or if the client gets no answer at all, start with [PostgreSQL connection fails](../../../runbook/troubleshooting/postgresql-connection-fails.md).

The error names the address that PostgreSQL sees. Use this one, because it can differ from the client's own address.

## 2. Look at the current rules

```sql
SHOW hba_file;
SELECT rule_number, type, database, user_name, address, auth_method
FROM pg_hba_file_rules;
```

The **first** matching rule decides. Your new rule must stand above any broader rule for the same client.

## 3. Add the rule

```bash
sudo cp -p /var/lib/pgsql/18/data/pg_hba.conf /var/lib/pgsql/18/data/pg_hba.conf.$(date +%F)
sudo vi /var/lib/pgsql/18/data/pg_hba.conf
```

```text
# TYPE  DATABASE  USER         ADDRESS         METHOD
host    shop      report_tool  192.0.2.25/32   scram-sha-256
```

`/32` means exactly one address. A whole network looks like `192.0.2.0/24`. Avoid `all` and `0.0.0.0/0`, and never use `trust` for a network address.

If the server has TLS, write `hostssl` instead of `host`. Then unencrypted connections don't match. See [Require encrypted connections](require-encrypted-connections.md).

## 4. Check, then reload

PostgreSQL can check the file **before** you use it:

```sql
SELECT line_number, error FROM pg_hba_file_rules WHERE error IS NOT NULL;
```

No rows? Then load it:

```sql
SELECT pg_reload_conf();
```

A reload doesn't disconnect anyone, and existing sessions keep their connection. If the file has an error, PostgreSQL keeps the old rules and writes the reason to its log. But the next **restart** would fail, so never leave a broken file behind.

## 5. Validate

From the client:

```bash
psql -h 192.0.2.10 -U report_tool -d shop -c "SELECT current_user, inet_client_addr()"
```

Also test what must **not** work: another database, or another role. It should say `no pg_hba.conf entry`.

## Risks and recovery notes

- To go back, copy the saved file back, check it as in step 4, and reload.
- This doesn't end sessions that are already open. End those with `pg_terminate_backend`.

## Related

- [Roles and access](../../explanations/postgresql/roles-and-access.md)
- [Privileges and authentication](../../references/postgresql/privileges-and-authentication.md)
- [The pg_hba.conf file](https://www.postgresql.org/docs/18/auth-pg-hba-conf.html)
