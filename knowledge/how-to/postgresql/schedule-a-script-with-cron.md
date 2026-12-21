---
description: Run a script at fixed times with cron on RHEL, with a log, no overlapping runs, and a way to notice failures.
owner: Claude
status: draft
level: beginner
topics: [rhel, automation]
last_reviewed:
---

# Schedule a script with cron

**Use case:** a script, such as a disk report or a backup, must run by itself at fixed times.

**Outcome:** it runs on time, writes a log, never runs twice at once, and you can prove that it ran.

> **Status: draft.** The wrapper with `flock` was tested in December 2026 on Ubuntu. The service and log commands are for RHEL and have not yet been run there.

## Scope and prerequisites

- A script that works by hand, and returns an exit code other than `0` when it fails
- `cron` installed and running:

```bash
rpm -q cronie || sudo dnf install -y cronie
sudo systemctl enable --now crond
```

## 1. Choose the user

Run the job as the user with the **fewest** rights that are enough. For most database jobs that is `postgres`. Avoid `root`.

## 2. Test the script like cron does

`cron` starts with almost no environment, and most failures come from this. Imitate it:

```bash
sudo -u postgres env -i HOME=/var/lib/pgsql PATH=/usr/bin:/bin /usr/local/bin/my-script.sh; echo "Exit code: $?"
```

If a command isn't found, use its full path in the script, or set `PATH` at the top of it.

## 3. Prepare the log

```bash
sudo install -d -o postgres -g postgres -m 750 /var/log/dba-scripts
```

## 4. Add the job

```bash
sudo crontab -u postgres -e
```

```text
15 1 * * * flock -n /tmp/my-script.lock /usr/local/bin/my-script.sh >> /var/log/dba-scripts/my-script.log 2>&1
```

This runs every day at 01:15.

| Part | Why |
|---|---|
| `flock -n` | If the last run hasn't finished, this one ends at once, instead of running next to it |
| `>> ... 2>&1` | Keeps the output and the errors |

For other times, see [Cron times](../../references/postgresql/bash-scripting.md#cron-times).

A `%` has a special meaning in a crontab. Write it as `\%`, or keep it inside the script.

## 5. Validate

Set the time to a few minutes from now, wait, then check that it started and what it wrote:

```bash
sudo journalctl -u crond --since "10 minutes ago" --no-pager
sudo tail -n 20 /var/log/dba-scripts/my-script.log
```

Then set the real time, and list the jobs with `sudo crontab -u postgres -l`.

## 6. Notice when it fails

A job that fails silently is worse than none, because people rely on it.

- Write the time and the result at the end of every run.
- Let your monitoring check the **age** of the last success. This also finds jobs that never started.
- Limit the log. Create `/etc/logrotate.d/dba-scripts`:

```text
/var/log/dba-scripts/*.log {
    su postgres postgres
    weekly
    rotate 8
    compress
    missingok
    notifempty
}
```

Test it without changing anything: `sudo logrotate -d /etc/logrotate.d/dba-scripts`.

## Risks and recovery notes

- `cron` uses the server's time zone. Between 02:00 and 03:00, a job can be skipped or run twice when daylight saving time changes. Avoid that hour.
- If the server is off at the planned time, the job doesn't run later. A `systemd` timer with `Persistent=true` does.
- `crontab -r` deletes all jobs without asking, and `r` is next to `e` on the keyboard. Keep a copy in Git.
- Never put a password in a crontab. Use `~/.pgpass`.

## Related

- [Write your first Bash script](../../tutorials/postgresql/write-your-first-bash-script.md)
- [crontab format](https://man7.org/linux/man-pages/man5/crontab.5.html)
