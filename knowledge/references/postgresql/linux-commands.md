---
description: Linux commands that a PostgreSQL DBA uses on RHEL and Rocky Linux: files, permissions, packages, services, logs, disk, and network.
owner: Claude
status: draft
level: beginner
topics: [postgresql, rhel]
last_reviewed:
---

# Linux commands for DBAs

**Scope:** common commands on RHEL 9 and compatible systems such as Rocky Linux, with PostgreSQL 18 from PGDG packages. For PostgreSQL's own files, see [Where things are on RHEL](terms.md#where-things-are-on-rhel). For lessons, see [Use basic Linux commands](../../tutorials/postgresql/use-basic-linux-commands.md).

> **Status: draft.** Checked against the manual pages. The commands for packages, services, and the firewall have not yet been run on RHEL.

Commands marked **!** change or delete something. For help, use `man <command>` or `<command> --help`.

## Files and directories

| Command | What it does |
|---|---|
| `pwd` | Shows the current directory |
| `ls -lah` | Lists all files with sizes, owners, and permissions |
| `cd <dir>`, `cd -` | Changes the directory, goes back to the last one |
| `mkdir -p a/b/c` | Creates a directory, and its parents if needed |
| `cp -p <from> <to>` | Copies a file, and keeps its time and permissions |
| `mv <from> <to>` **!** | Moves or renames. Overwrites without asking; `-i` asks. |
| `rm <file>` **!** | Deletes a file. There is no undo. |
| `rm -r <dir>` **!** | Deletes a directory with everything in it. Check with `ls` first. |
| `find /var/log -name "*.log" -mtime +30` | Finds files older than 30 days |

## Reading text

| Command | What it does |
|---|---|
| `less <file>` | Shows a file page by page. `/word` searches, `G` goes to the end, `q` quits. |
| `head -n 20 <file>`, `tail -n 20 <file>` | First or last 20 lines |
| `tail -f <file>` | Follows a file while it grows. Ctrl+C stops. |
| `grep -i error <file>` | Lines that contain `error`, in any case |
| `grep -rn "text" <dir>` | Searches all files in a directory |
| `wc -l <file>` | Counts lines |
| `diff <old> <new>` | Shows the differences between two files |
| `sort`, `uniq -c` | Sorts lines, counts equal lines that follow each other |

## Combining commands

| Sign | Meaning |
|---|---|
| `a \| b` | Sends the output of `a` to `b` |
| `> file` **!** | Writes output to a file, and replaces its contents |
| `>> file` | Adds output to the end of a file |
| `2>&1` | Sends errors to the same place as the output |
| `a && b` | Runs `b` only if `a` worked |
| `a \|\| b` | Runs `b` only if `a` failed |

## Users and permissions

| Command | What it does |
|---|---|
| `whoami`, `id <user>` | Shows who you are, and the groups of a user |
| `sudo <command>` | Runs one command as `root` |
| `sudo -iu postgres` | Opens a shell as `postgres`. `exit` leaves it. |
| `chmod 640 <file>` **!** | Changes the permissions |
| `chown postgres:postgres <file>` **!** | Changes the owner and the group |

Permissions are three numbers: owner, group, others. Add 4 for read, 2 for write, and 1 for execute.

| Number | Text | Use |
|---|---|---|
| `600` | `rw-------` | Password files, private keys |
| `640` | `rw-r-----` | Logs that a group may read |
| `700` | `rwx------` | The PostgreSQL data directory |
| `755` | `rwxr-xr-x` | Scripts and programs |

## Packages

| Command | What it does |
|---|---|
| `dnf search <word>` | Finds packages |
| `dnf info <package>` | Shows the version and the source |
| `sudo dnf install <package>` **!** | Installs |
| `dnf check-update` | Lists available updates |
| `sudo dnf upgrade` **!** | Installs all updates. Can include PostgreSQL. |
| `rpm -qa 'postgresql*'` | Lists installed PostgreSQL packages |
| `dnf history` | Shows what was installed, and when |

## Services

| Command | What it does |
|---|---|
| `systemctl status postgresql-18` | State, and the last log lines |
| `sudo systemctl start postgresql-18` **!** | Starts now |
| `sudo systemctl stop postgresql-18` **!** | Stops, and disconnects everyone |
| `sudo systemctl restart postgresql-18` **!** | Stops and starts, and disconnects everyone |
| `sudo systemctl reload postgresql-18` | Reads the configuration again. Nobody is disconnected. |
| `sudo systemctl enable --now postgresql-18` **!** | Starts now, and at every boot |
| `systemctl is-enabled postgresql-18` | Shows whether it starts at boot |
| `systemctl --failed` | Lists failed services |

## Logs

| Command | What it does |
|---|---|
| `sudo journalctl -u postgresql-18 -n 50 --no-pager` | Last 50 lines of a service |
| `sudo journalctl -u postgresql-18 --since "1 hour ago"` | The last hour |
| `sudo journalctl -p err -b` | Errors since the last boot |
| `sudo ls -lt /var/lib/pgsql/18/data/log` | PostgreSQL's own logs, newest first |

## Processes and memory

| Command | What it does |
|---|---|
| `top` | Processes that use the most CPU. `M` sorts by memory, `q` quits. |
| `ps -fu postgres` | All processes of the user `postgres` |
| `free -h` | Memory. Look at `available`, not at `free`. |
| `uptime` | Time since boot, and the load |
| `vmstat 1 5` | CPU, memory, and disk activity, five times |

Never use `kill -9` on a PostgreSQL process. The whole server then restarts and recovers. Use `pg_cancel_backend` or `pg_terminate_backend` in SQL.

## Disk

| Command | What it does |
|---|---|
| `df -h`, `df -i` | Free space, free inodes |
| `sudo du -xh --max-depth=1 <dir> \| sort -h` | Size of each subdirectory, largest last |
| `lsblk` | Disks and partitions |

## Network

| Command | What it does |
|---|---|
| `ip -brief address` | Addresses of this machine |
| `sudo ss -ltnp` | Open ports, and which program uses them |
| `pg_isready -h <host> -p 5432` | Whether PostgreSQL answers |
| `sudo firewall-cmd --list-all` | Firewall rules |
| `ssh <user>@<host>` | Opens a shell on another machine |
| `scp <file> <user>@<host>:<dir>` | Copies a file to another machine |

## Sources

- [Linux manual pages](https://man7.org/linux/man-pages/)
- [systemctl](https://man7.org/linux/man-pages/man1/systemctl.1.html), [journalctl](https://man7.org/linux/man-pages/man1/journalctl.1.html)
