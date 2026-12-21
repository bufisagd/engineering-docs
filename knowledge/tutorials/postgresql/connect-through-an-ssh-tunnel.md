---
description: Reach a PostgreSQL 18 server that is not open to the network, through an SSH tunnel.
owner: Claude
status: draft
level: intermediate
topics: [postgresql, security, rhel]
last_reviewed:
---

# Connect through an SSH tunnel

The safest database port is one that nobody can reach. But then, how do you connect from your own computer? In this tutorial you use an SSH connection as a private corridor to the database.

> **Status: draft.** The tunnel was tested in December 2026 with PostgreSQL 18.7 and OpenSSH on one Ubuntu machine. Not yet run between two machines, or on RHEL.

Allow about 20 minutes.

## What you will have at the end

- A connection from your computer to a database that listens only on `localhost`
- A short name that opens the tunnel

## Prerequisites

- The practice VM from [stage 1](README.md#stage-1-linux-and-installation). From your own computer, you can log in with `ssh`.
- `psql` or another client, such as DBeaver or pgAdmin, on **your own computer**

The examples use the user `yourname` and the VM `192.0.2.10`. If you use port forwarding, write `-p 2222 yourname@127.0.0.1` instead.

## Step 1: See that the door is closed

On the VM:

```bash
sudo -iu postgres psql -c "SHOW listen_addresses"
```

It shows `localhost`. From your own computer, this fails, and that is good:

```bash
psql -h 192.0.2.10 -U shop_user -d shop
```

## Step 2: Open the tunnel

On your own computer:

```bash
ssh -N -L 15432:localhost:5432 yourname@192.0.2.10
```

It seems to hang. That is correct: the tunnel is open for as long as this command runs.

| Part | Meaning |
|---|---|
| `-L 15432:...` | Open the port 15432 on **my** computer |
| `localhost:5432` | The destination, **as seen from the VM** |
| `-N` | Only the tunnel, no shell |

```mermaid
flowchart LR
    A["psql on your computer"] --> B["localhost:15432"]
    B ==>|SSH, encrypted| C["VM"]
    C --> D["localhost:5432, PostgreSQL"]
```

## Step 3: Use it

In a second terminal on your own computer:

```bash
psql -h localhost -p 15432 -U shop_user -d shop -c "SELECT inet_client_addr(), inet_server_port()"
```

The server says that the client address is `127.0.0.1` and the port `5432`. For PostgreSQL, you **are** local. So the rules for `127.0.0.1` in `pg_hba.conf` apply to everybody who uses a tunnel, and none of them may use `trust`.

## Step 4: Close it

Press Ctrl+C in the first terminal, and try step 3 again. You get `Connection refused`.

## Step 5: Give it a name

Add this to `~/.ssh/config` on your own computer:

```text
Host shop-db
    HostName 192.0.2.10
    User yourname
    LocalForward 15432 localhost:5432
    ExitOnForwardFailure yes
    ServerAliveInterval 60
```

Now `ssh -N shop-db` is enough. `ExitOnForwardFailure` ends the command if the port 15432 is already in use, instead of giving you a tunnel that doesn't work.

## If something goes wrong

| What you see | Cause |
|---|---|
| `Address already in use` | An old tunnel is still open, or another program uses the port. Choose another one. |
| `channel ...: open failed: connect failed` | PostgreSQL isn't running on the VM, or the destination is wrong |
| `administratively prohibited` | The SSH server doesn't allow tunnels (`AllowTcpForwarding`) |
| `password authentication failed` | The tunnel works. The database password is wrong. |

## What you learned

- With a tunnel, the database port stays closed for the network.
- The destination is seen from the SSH server, not from your computer.
- PostgreSQL sees a local client. The privileges of the role still apply.

A tunnel is good for people. Applications should use TLS, because a tunnel is one more thing that can stop.

## Exercise

Close the tunnel. Connect with `sslmode=verify-full` through a new one, using the certificate from the last tutorial. Which host name do you use, and why does it work? Then check `pg_stat_ssl`. Your data is now encrypted twice.

## Next steps

- Next tutorial: [Encrypt a column](encrypt-a-column.md)
- Log in without a password: [Log in with an SSH key](../../how-to/postgresql/log-in-with-an-ssh-key.md)
- All tutorials for this stage: [Stage 4: Security](README.md#stage-4-security)
- Learning path: [PostgreSQL DBA](../../../learning-paths/postgresql-dba.md#stage-4-security), stage 4

## Sources

- [Secure TCP/IP connections with SSH tunnels](https://www.postgresql.org/docs/18/ssh-tunnels.html)
