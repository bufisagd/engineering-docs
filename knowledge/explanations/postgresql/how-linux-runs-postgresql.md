---
description: How PostgreSQL 18 uses Linux users, files, permissions, services, and logs, and why this matters to a DBA.
owner: Claude
status: draft
level: beginner
topics: [postgresql, rhel, architecture]
last_reviewed:
---

# How Linux runs PostgreSQL

To Linux, PostgreSQL is a normal program. It runs as a user, reads files, listens on a port, and writes a log. So many "database problems" are really Linux problems: a full disk, a wrong owner, or a service that nobody enabled.

> **Status: draft.** Written for PostgreSQL 18 with PGDG packages on RHEL. Not yet reviewed by a second person.

## The big picture

```mermaid
flowchart TD
    S[systemd] -->|starts and watches| P[PostgreSQL processes]
    U[Linux user postgres] -->|owns| P
    U -->|owns| D[(Data directory)]
    P <--> D
    P --> L[Logs]
    C[Client] -->|port 5432 or local socket| P
```

| Linux idea | What it does for PostgreSQL | Command |
|---|---|---|
| Package | Installs the programs | `dnf`, `rpm` |
| User | Decides which files PostgreSQL may use | `id postgres` |
| Service | Starts it at boot, and restarts or stops it cleanly | `systemctl` |
| Port and socket | Let clients in | `ss -tln` |
| Log | Says what went wrong | `journalctl`, and PostgreSQL's own log |

## The user `postgres`

The installation creates a Linux user called `postgres`. All PostgreSQL processes run as this user, and it owns the data directory. This limits the damage: if someone breaks into PostgreSQL, they aren't `root`.

There is also a database role called `postgres`. **They are two different accounts with the same name.** One belongs to Linux, the other to the database. They meet in one place: over the local socket, PostgreSQL can ask Linux who you are. This is **peer** authentication, and it is why `sudo -iu postgres psql` needs no password.

## The files

| Path | Contains | If it is lost |
|---|---|---|
| `/usr/pgsql-18/` | The programs | Install the package again |
| `/var/lib/pgsql/18/data/` | All your data, and the settings | You need a backup |

This is why an update of the programs doesn't touch your data, and why removing the package doesn't remove it either.

Only `postgres` may read the data directory. PostgreSQL checks this, and doesn't start if the permissions are too open. A well-meant `chmod -R 777` therefore stops the database. So does copying files into it as `root`, because the owner is then wrong.

RHEL adds a second guard, **SELinux**. It gives every file a label, and allows a service to use only files with the right one. If the owner and the permissions look right, but PostgreSQL still says "Permission denied", for example after you moved the data directory, check SELinux. Don't turn it off.

## The service

`systemd` is the first process that Linux starts, and it starts the others. For PostgreSQL it does three things:

1. It starts the server at boot, **if the service is enabled**.
2. It runs it as the right user, with the right data directory.
3. It stops it cleanly at shutdown, so that no crash recovery is needed.

Use `systemctl` even though PostgreSQL has its own tool, `pg_ctl`. If you start the server by hand, `systemd` doesn't know about it, and shows the service as stopped while it is running.

Two kinds of change are easy to mix up:

| Action | Effect on users | Needed for |
|---|---|---|
| Reload | None | Most settings, and `pg_hba.conf` |
| Restart | Everyone is disconnected | Some settings, such as `shared_buffers`, and updates of the programs |

## The logs

There are two, and beginners often read the wrong one:

- **The system journal** (`journalctl -u postgresql-18`) shows whether the service started and stopped.
- **PostgreSQL's own log** (`/var/lib/pgsql/18/data/log/`) shows errors in queries, failed logins, and most details.

If the server doesn't start at all, begin with the journal. It often tells you to look in the other log.

## What PostgreSQL needs from Linux

| Resource | What happens if it runs out |
|---|---|
| Disk | Writes fail. If the disk with `pg_wal` is full, the whole server stops. |
| Memory | Linux may kill a process. PostgreSQL then disconnects everyone and recovers. |
| Correct time | Logs and timestamps are misleading |

This is why the first checks on a sick database server are Linux commands: `systemctl status`, `df -h`, `free -h`, and the logs.

## Common misunderstandings

- **"`root` can do everything, so I run PostgreSQL as `root`."** It refuses to start as `root`, on purpose.
- **"The service is running, so it will be there after a reboot."** Only if it is enabled. Running and enabled are separate.
- **"I can free space by deleting old files in `pg_wal`."** They aren't normal logs. Without them, the database may not start again.
- **"Copying the data directory is a backup."** Not while the server is running. Files change during the copy, and it may be useless.

## Related

- Try it: [Use basic Linux commands](../../tutorials/postgresql/use-basic-linux-commands.md), [Set up PostgreSQL on RHEL](../../tutorials/postgresql/setup-on-rhel.md)
- Look up a command: [Linux commands for DBAs](../../references/postgresql/linux-commands.md)
- See what happens inside the server: [PostgreSQL architecture](architecture.md)
- Fix it: [PostgreSQL service does not start](../../../runbook/troubleshooting/postgresql-service-does-not-start.md)

## Sources

- [Server setup and operation](https://www.postgresql.org/docs/18/runtime.html)
- [Peer authentication](https://www.postgresql.org/docs/18/auth-peer.html)
- [systemctl](https://man7.org/linux/man-pages/man1/systemctl.1.html)
