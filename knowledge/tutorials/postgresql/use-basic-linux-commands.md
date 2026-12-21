---
description: Use the Linux commands that a DBA needs every day: files, permissions, packages, services, logs, disks, and network.
owner: Claude
status: draft
level: beginner
topics: [rhel]
last_reviewed:
---

# Use basic Linux commands

A DBA spends a lot of time in a Linux terminal. In this tutorial you use the most important commands on your own VM, and learn how to read their answers. Don't learn them by heart. Know that they exist, and look up the details in the [Linux command reference](../../references/postgresql/linux-commands.md).

> **Status: draft.** The file, text, and permission commands were run in December 2026 on Ubuntu. The commands with `dnf`, `systemctl`, and `journalctl` are based on the RHEL documentation, and have not yet been run on Rocky Linux.

## What you will have at the end

- A folder with a small log file that you created, searched, and protected
- A first look at the services, logs, disks, and network of your server

Allow about 45 minutes.

## Prerequisites

- [Install Rocky Linux on a virtual machine](install-rocky-linux.md), and an SSH connection to the VM

## Step 1: Move around

```bash
pwd
ls -la
cd /etc
pwd
cd
pwd
```

| Command | Meaning |
|---|---|
| `pwd` | Where am I? |
| `ls -la` | What is here? With details (`-l`), and with hidden files (`-a`), whose names start with a dot. |
| `cd /etc` | Go to `/etc`, where configuration files are |
| `cd` | Go back to your home directory |

A path that starts with `/` is **absolute**: it means the same everywhere. Other paths start from where you are.

Two keys save you hours. **Tab** completes a file name, and the **up arrow** brings back earlier commands.

## Step 2: Create, read, and copy files

```bash
mkdir -p ~/practice
cd ~/practice
for i in $(seq 1 200); do echo "2026-12-21 INFO request $i ok"; done > app.log
echo "2026-12-21 ERROR disk is full" >> app.log
wc -l app.log
head -n 3 app.log
tail -n 3 app.log
cp app.log app-copy.log
mv app-copy.log old.log
ls -l
```

`>` writes the output of a command to a file, and **replaces** what was there. `>>` adds to the end. The file has 201 lines.

Now open it with `less app.log`. Use the arrow keys to move, `/ERROR` and Enter to search, and `q` to quit. Use `less` for large files, because it doesn't load everything first.

## Step 3: Search

```bash
grep ERROR app.log
grep -c INFO app.log
grep -n "request 42 " app.log
grep INFO app.log | tail -n 2
```

`grep` prints the lines that contain a text. `-c` counts them, and `-n` shows the line number.

The `|` is a **pipe**: it gives the output of one command to the next. Small commands joined by pipes are the main idea of the Linux terminal.

## Step 4: Protect a file

```bash
echo "not-a-real-password" > secret.txt
ls -l secret.txt
chmod 600 secret.txt
ls -l secret.txt
```

After `chmod`, the line starts with `-rw-------`. Read it in groups of three, after the first character:

| Part | Applies to | Here |
|---|---|---|
| `rw-` | The owner | May read and write |
| `---` | The group | Nothing |
| `---` | Everyone else | Nothing |

In numbers, read is 4, write is 2, and execute is 1. So `600` is `rw-------`, and `755` is `rwxr-xr-x`.

Now try to read a file that isn't yours:

```bash
cat /etc/shadow
sudo ls -l /etc/shadow
```

The first command says `Permission denied`: this file holds the passwords of the system. When you see this error, first ask **who should own the file**. Don't answer it with `chmod 777`, which lets everyone change it. PostgreSQL even refuses to start if others can read its data directory.

## Step 5: Install a program

```bash
sudo dnf install -y man-db tree
tree ~/practice
rpm -q tree
dnf info tree
man ls
```

`dnf` finds and installs packages. `rpm -q` shows whether one is installed, and which version. `man` opens the manual of a command, and works like `less`.

## Step 6: Look at a service

A **service** is a program that runs in the background. `systemd` starts and watches services, and you control it with `systemctl`:

```bash
systemctl status sshd --no-pager
systemctl is-enabled sshd
systemctl list-units --type=service --state=running --no-pager
systemctl --failed --no-pager
```

Keep two words apart:

- **Active** means that it is running now.
- **Enabled** means that it starts when the server boots.

A service that is active but not enabled works until the next reboot, and then "suddenly" fails. PostgreSQL will be a service too.

## Step 7: Read the logs

```bash
sudo journalctl -u sshd -n 20 --no-pager
sudo journalctl -p err --since "1 hour ago" --no-pager
```

`-u` chooses a service, `-n` the number of lines, and `-p err` shows only errors. When something doesn't work, read the log **before** you change anything.

Add `-f` to follow a log live. Try it: run `sudo journalctl -u sshd -f`, and connect with SSH from a second terminal. Press Ctrl+C to stop.

## Step 8: Check disk, memory, and network

```bash
df -h
du -sh ~/practice
free -h
ip -brief address
ss -tln
```

| Command | Question |
|---|---|
| `df -h` | How full is each disk? Look at the `Use%` column. |
| `du -sh` | How big is this folder? |
| `free -h` | How much memory is available? Look at `available`, not `free`. |
| `ip -brief address` | Which IP addresses does this server have? |
| `ss -tln` | On which ports do programs wait for connections? You see port 22 for SSH. |

A full disk is one of the most common reasons why a database stops, so `df -h` is a good first check.

## Step 9: Clean up

> **Warning:** `rm` deletes at once. There is no recycle bin. Read the path twice, and never run `rm -r` with `sudo` on a path you haven't checked with `ls` first.

```bash
cd
ls practice
rm -r practice
```

## What you learned

- Files have an owner, a group, and permissions. `Permission denied` is a question about ownership.
- `systemctl` controls services, and `journalctl` shows their logs.
- `df`, `free`, and `ss` answer the first three questions about a sick server.

## Exercise

Without looking back, find out: which user owns `/var/log`, how full the disk with `/` is, and at what time SSH was last started. Then write down the commands you used.

## Next steps

- Next tutorial: [Write your first Bash script](write-your-first-bash-script.md)
- Understand why these commands matter for a database: [How Linux runs PostgreSQL](../../explanations/postgresql/how-linux-runs-postgresql.md)
- Look up a command: [Linux commands for DBAs](../../references/postgresql/linux-commands.md)
- All tutorials for this stage: [Stage 1: Linux and installation](README.md#stage-1-linux-and-installation)
- Learning path: [PostgreSQL DBA](../../../learning-paths/postgresql-dba.md#stage-1-linux-and-installation), stage 1

## Sources

- [The Linux Command Line](https://linuxcommand.org/tlcl.php), a free book
- [systemctl](https://man7.org/linux/man-pages/man1/systemctl.1.html), [journalctl](https://man7.org/linux/man-pages/man1/journalctl.1.html)
