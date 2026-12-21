---
description: Find out why a client cannot connect to PostgreSQL 18, using the exact error message, and fix it safely.
owner: Claude
status: draft
level: intermediate
topics: [postgresql, rhel, troubleshooting]
last_reviewed:
---

# PostgreSQL connection fails

> **Status: draft.** The error messages were reproduced on version 16, except for `No route to host`, `too many clients already`, and `the database system is starting up`. The RHEL and firewall commands have not been run.

## Symptom and scope

An application or `psql` cannot connect to PostgreSQL. This guide is for PostgreSQL 18 from PGDG packages on RHEL.

## Impact and urgency

Find out who is affected first, because it points to the cause:

| Who cannot connect | Likely area | Urgency |
|---|---|---|
| Everyone | The service, or the connection limit | High |
| One network or one machine | Firewall, address, or `pg_hba.conf` | Medium to high |
| One user or application | Password, role, or database name | Medium |

Also ask: did it work before, and what changed since?

## Initial checks

These checks only read information.

**1. Get the exact error message.** Run this on the machine that cannot connect, with your own values:

```bash
psql -h 192.0.2.10 -U app_owner -d app_db -c "SELECT 1"
```

**2. On the server, check the service:**

```bash
systemctl is-active postgresql-18
/usr/pgsql-18/bin/pg_isready
```

`accepting connections` means that PostgreSQL itself is fine. If the service is not `active`, see [PostgreSQL service does not start](postgresql-service-does-not-start.md).

**3. Read the server log:**

```bash
sudo sh -c 'tail -n 50 "$(ls -t /var/lib/pgsql/18/data/log/*.log | head -1)"'
```

The log often says more than the client sees. If it contains **no** entry for your attempt, the connection probably did not reach PostgreSQL: look at the network.

## Interpret the error

**The connection does not reach PostgreSQL:**

| Message | Likely cause | Go to |
|---|---|---|
| `could not translate host name` | Wrong name, or a DNS problem | Check the name with `getent hosts NAME` |
| `Connection refused` | The service is down, or does not listen on this address or port | [A](#a-not-listening) |
| `timeout expired` or `No route to host` | A firewall or the network blocks the connection | [B](#b-blocked-by-a-firewall) |
| `connection to server on socket ... No such file or directory` | The service is down, or the port or socket directory is wrong | [A](#a-not-listening) |

**PostgreSQL answers, but refuses:**

| Message | Likely cause | Go to |
|---|---|---|
| `no pg_hba.conf entry for host` | No rule allows this client | [C](#c-no-matching-rule) |
| `password authentication failed` | Wrong password, unknown role, or no password set | [D](#d-password-fails) |
| `Peer authentication failed` | A local connection as a different Linux user | Add `-h localhost` to use a password |
| `database ... does not exist` | Wrong name. Without `-d`, `psql` uses the user name. | List the names with `\l` |
| `permission denied for database` | The role may not connect to this database | Ask the database owner for access |
| `too many clients already` or `remaining connection slots are reserved` | The connection limit is reached | [E](#e-too-many-connections) |
| `the database system is starting up` | Crash recovery, or a recent start | Wait, and follow the log |

## Causes and safe fixes

### A. Not listening

```bash
sudo ss -ltnp 'sport = :5432'
sudo -iu postgres psql -c "SHOW listen_addresses" -c "SHOW port"
```

If PostgreSQL listens only on `127.0.0.1`, other machines cannot connect. Changing `listen_addresses` needs a **restart, which disconnects everyone**. Follow step 7 of [Install PostgreSQL on RHEL](../procedures/postgresql-install-on-rhel.md#7-allow-the-application-network), with approval.

### B. Blocked by a firewall

From the client:

```bash
timeout 5 bash -c '</dev/tcp/192.0.2.10/5432' && echo open || echo blocked
```

On the server:

```bash
sudo firewall-cmd --list-all
```

If the server allows the client's network, a firewall in between may block it. Ask the network team. Do not turn off the firewall to test.

### C. No matching rule

The message contains the address, user, database, and whether the connection is encrypted, exactly as PostgreSQL sees them. Compare these with the rules:

```bash
sudo -iu postgres psql -c "SELECT line_number, type, database, user_name, address, netmask, auth_method, error FROM pg_hba_file_rules"
```

Keep in mind:

- PostgreSQL uses the **first** rule that matches, even if a later one fits better.
- `no encryption` in the message may mean that only `hostssl` rules exist. Then connect with TLS instead of adding a weaker rule.
- The address may be that of a proxy or pooler, not of the client.

If access is approved, add a rule that is as narrow as possible. Then check it, and reload. A reload does not disconnect anyone:

```bash
sudo -iu postgres psql -c "SELECT line_number, error FROM pg_hba_file_rules WHERE error IS NOT NULL"
sudo -iu postgres psql -c "SELECT pg_reload_conf()"
```

Never use `trust` or `0.0.0.0/0` as a quick fix. Anyone who reaches the server could then try to log in, or with `trust`, get in without a password.

### D. Password fails

The client always sees the same message, so that attackers learn nothing. The server log has the reason in its `DETAIL` line, such as `User "app_owner" has no password assigned`.

Check the role:

```bash
sudo -iu postgres psql -c "SELECT rolname, rolcanlogin, rolvaliduntil FROM pg_roles WHERE rolname = 'app_owner'"
```

| Result | Meaning |
|---|---|
| No row | The role does not exist. Check the spelling, including capital letters. |
| `rolcanlogin` is `f` | The role is not meant for logging in |
| `rolvaliduntil` is in the past | The password has expired |
| Everything looks fine | The password is wrong. Also check the application's configuration and `~/.pgpass`. |

Set a new password only with the role owner's approval, because **every application that uses the old one will stop working**:

```bash
sudo -iu postgres psql -c "\password app_owner"
```

### E. Too many connections

A superuser can usually still connect, because three slots are reserved:

```bash
sudo -iu postgres psql -c "SELECT usename, application_name, client_addr, state, count(*) FROM pg_stat_activity WHERE backend_type = 'client backend' GROUP BY 1, 2, 3, 4 ORDER BY 5 DESC"
```

- **Many `idle` connections from one application:** it probably does not close them. Ask its owner to fix or restart it.
- **Many `active` ones:** they may wait for a lock. See [Resolve blocking sessions](../../knowledge/how-to/postgresql/resolve-blocking-sessions.md).

Raising `max_connections` is rarely the right first step, and needs a restart. See [Size memory and connections](../../knowledge/how-to/postgresql/size-memory-and-connections.md).

## Validate

Repeat the first check from the **same machine and with the same user** as the failing client. Then ask the application owner to confirm that the application works.

If you changed `pg_hba.conf` or the firewall, also check that a machine that should *not* have access is still refused.

## When to escalate

Contact the DBA on call if:

- Nobody can connect to a production database
- The fix needs a restart, or access for a new network
- Failed logins come from an unknown address. This may be an attack: tell the security team too.
- The message is not in the tables above

Include the exact error, the client's address, the time, and the matching log lines. **Never include passwords.**

## Related

- [Install PostgreSQL on RHEL](../procedures/postgresql-install-on-rhel.md)
- [Official documentation: client connection problems](https://www.postgresql.org/docs/18/client-authentication-problems.html)
