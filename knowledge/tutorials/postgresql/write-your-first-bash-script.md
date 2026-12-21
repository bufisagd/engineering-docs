---
description: Write a Bash script that warns about full disks, and run it every hour with cron.
owner: Claude
status: draft
level: beginner
topics: [rhel, automation]
last_reviewed:
---

# Write your first Bash script

A script is a file with commands that run one after the other. In this tutorial you write one that checks how full the disks are. You build it in small steps, and at the end the server runs it every hour.

> **Status: draft.** The script was run in December 2026 with Bash 5.1 on Ubuntu, and checked with ShellCheck. The `cron` steps have not yet been run on Rocky Linux.

## What you will have at the end

- A script, `disk-report.sh`, that reports each disk and warns when one is too full
- An hourly job that writes the report to a log file

Allow about 45 minutes.

## Prerequisites

- [Use basic Linux commands](use-basic-linux-commands.md)
- An editor. `nano` is easy: `sudo dnf install -y nano`. Save with Ctrl+O and Enter, and leave with Ctrl+X.

## Step 1: Make a script that runs

```bash
mkdir -p ~/bin
nano ~/bin/disk-report.sh
```

Type these lines, and save:

```bash
#!/usr/bin/env bash
echo "Report from $(hostname) at $(date '+%Y-%m-%d %H:%M')"
```

The first line says which program runs the file. `$( ... )` runs a command and puts its output into the text. Now try it:

```bash
~/bin/disk-report.sh
```

You see `Permission denied`, because a new file isn't executable. Fix it, and try again:

```bash
chmod u+x ~/bin/disk-report.sh
~/bin/disk-report.sh
```

## Step 2: Use variables

Add these lines at the end of the script:

```bash
limit=80
echo "Warning limit: ${limit}%"
```

Two rules about variables cause most beginner errors:

- **No spaces** around `=`. With `limit = 80`, Bash looks for a program called `limit`.
- Put `"quotes"` around a variable when you use it. Without them, a value with a space becomes two words.

## Step 3: Add a loop and a condition

Replace the whole script with this version:

```bash
#!/usr/bin/env bash
# Reports how full each disk is, and warns above a limit.
# Usage: disk-report.sh [limit in percent, default 80]
set -euo pipefail

limit="${1:-80}"
problems=0

echo "Report from $(hostname) at $(date '+%Y-%m-%d %H:%M'), limit ${limit}%"

while read -r percent mount; do
    used="${percent%\%}"
    if [[ "$used" -ge "$limit" ]]; then
        echo "WARNING  ${mount} is ${used}% full"
        problems=$((problems + 1))
    else
        echo "OK       ${mount} is ${used}% full"
    fi
done < <(df --output=pcent,target -x tmpfs -x devtmpfs -x efivarfs | tail -n +2)

if [[ "$problems" -gt 0 ]]; then
    exit 1
fi
```

Read it part by part:

| Part | Meaning |
|---|---|
| `set -euo pipefail` | Stop at the first error, and treat an unknown variable as an error. Put it in every script. |
| `${1:-80}` | The first argument, or `80` if there is none |
| `while read ...; do ... done` | Repeat for each line, with the first word in `percent` and the rest in `mount` |
| `< <( ... )` | The lines come from this command |
| `tail -n +2` | Skip the heading |
| `${percent%\%}` | Remove the `%` sign at the end, so that you can compare numbers |
| `[[ ... -ge ... ]]` | "Greater than or equal", for numbers |
| `exit 1` | Tell the caller that something is wrong |

`-x tmpfs` and the others leave out file systems that are only in memory.

Run it twice. With the limit `0`, every disk is a "problem", so you can test the warning without filling a disk:

```bash
~/bin/disk-report.sh
~/bin/disk-report.sh 0
```

## Step 4: Use the exit code

Every command returns a number. `0` means success, and anything else means a problem. `$?` holds the number of the last command:

```bash
~/bin/disk-report.sh > /dev/null; echo "Exit code: $?"
~/bin/disk-report.sh 0 > /dev/null; echo "Exit code: $?"
```

The first prints `0` if your disks have space, and the second prints `1`. Other programs can now react to your script:

```bash
if ~/bin/disk-report.sh 95 > /dev/null; then echo "All good"; else echo "Look at the disks"; fi
```

## Step 5: Run it every hour

`cron` starts commands at fixed times. Make sure it is installed and running:

```bash
sudo dnf install -y cronie
sudo systemctl enable --now crond
```

Open your list of jobs:

```bash
export EDITOR=nano
crontab -e
```

Add one line, with your own user name, and save:

```text
*/2 * * * * /home/yourname/bin/disk-report.sh >> /home/yourname/disk-report.log 2>&1
```

The five fields are minute, hour, day of the month, month, and day of the week. `*/2` in the first field means "every two minutes", which is good for testing. `>>` adds the output to a file, and `2>&1` includes error messages.

Wait three minutes, then check:

```bash
crontab -l
cat ~/disk-report.log
sudo journalctl -u crond -n 5 --no-pager
```

It works? Change `*/2 * * * *` to `0 * * * *`, which means "at minute 0 of every hour".

## If something goes wrong

| Symptom | Likely cause and fix |
|---|---|
| `Permission denied` | Run `chmod u+x` on the script |
| `limit: command not found` | You wrote spaces around `=` |
| `unbound variable` | A name is misspelled. `set -u` found it for you. |
| It works by hand, but not in `cron` | `cron` starts in a different environment, with a short `PATH`. Use full paths, and read the log. |

To see every command as it runs, start the script with `bash -x ~/bin/disk-report.sh`.

## What you learned

- A script needs a first line, execute permission, and `set -euo pipefail`.
- Exit codes tell other programs whether it worked.
- `cron` runs a script on time, but it needs full paths and a log.

## Exercise

Do the practice task of [stage 1](../../../learning-paths/postgresql-dba.md#stage-1-linux-and-installation) after the next tutorial: extend your script so that it also reports whether PostgreSQL is running. Hint: `systemctl is-active --quiet postgresql-18` prints nothing, and returns `0` only if the service is active. What should the exit code of your script be when the disks are fine, but PostgreSQL is stopped?

## Next steps

- Next tutorial: [Set up PostgreSQL on RHEL](setup-on-rhel.md)
- Make a scheduled job reliable: [Schedule a script with cron](../../how-to/postgresql/schedule-a-script-with-cron.md)
- Look up the syntax: [Bash scripting](../../references/postgresql/bash-scripting.md)
- All tutorials for this stage: [Stage 1: Linux and installation](README.md#stage-1-linux-and-installation)
- Learning path: [PostgreSQL DBA](../../../learning-paths/postgresql-dba.md#stage-1-linux-and-installation), stage 1

## Sources

- [The Linux Command Line](https://linuxcommand.org/tlcl.php), part 4
- [crontab file format](https://man7.org/linux/man-pages/man5/crontab.5.html)
- [ShellCheck](https://www.shellcheck.net/), which finds mistakes in scripts
