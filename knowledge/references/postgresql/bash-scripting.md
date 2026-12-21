---
description: Bash syntax for small DBA scripts: variables, conditions, loops, exit codes, PostgreSQL commands, and cron times.
owner: Claude
status: draft
level: beginner
topics: [postgresql, automation, rhel]
last_reviewed:
---

# Bash scripting

**Scope:** the parts of Bash that small database scripts need. For a lesson, see [Write your first Bash script](../../tutorials/postgresql/write-your-first-bash-script.md).

> **Status: draft.** The template and the examples were tested in December 2026 with Bash 5.1 and ShellCheck.

## Template

```bash
#!/usr/bin/env bash
# What this script does, in one line.
set -euo pipefail

database="${1:?Usage: $0 <database>}"
limit="${2:-80}"

log() { echo "$(date '+%F %T') $*"; }

log "Checking $database with limit $limit"
```

| Line | Meaning |
|---|---|
| `#!/usr/bin/env bash` | Run this file with Bash. Must be the first line. |
| `set -e` | Stop when a command fails |
| `set -u` | Stop when a variable doesn't exist, for example because of a typing error |
| `set -o pipefail` | A pipe fails if any part of it fails |

`set -e` doesn't stop for commands inside `if`, or before `&&` and `||`.

## Variables

| Syntax | Meaning |
|---|---|
| `name="shop"` | Sets a variable. **No spaces** around `=`. |
| `"$name"`, `"${name}_old"` | Uses it. Always with quotes. |
| `today=$(date +%F)` | Stores the output of a command |
| `$((used + 5))` | Calculates with whole numbers |
| `"${1:-80}"` | The first argument, or `80` if it is missing |
| `"${1:?message}"` | The first argument, or stop with a message |
| `$1`, `$#`, `"$@"` | First argument, number of arguments, all arguments |
| `$?` | Exit code of the last command |
| `'text $x'` | Single quotes: nothing is replaced |

## Conditions

```bash
if [[ "$used" -ge "$limit" ]]; then
    echo "too full"
elif [[ -z "$used" ]]; then
    echo "no value"
else
    echo "ok"
fi
```

| Test | True if |
|---|---|
| `"$a" == "$b"`, `"$a" != "$b"` | Texts are equal, or different |
| `-z "$a"`, `-n "$a"` | Text is empty, or not empty |
| `$a -eq $b`, `-ne`, `-lt`, `-le`, `-gt`, `-ge` | Numbers: `=`, `≠`, `<`, `≤`, `>`, `≥` |
| `-f file`, `-d dir` | The file or the directory exists |
| `-s file` | The file exists and isn't empty |

To test a command, leave out the brackets: `if pg_isready -q; then`.

## Loops and functions

```bash
for db in shop postgres; do
    echo "$db"
done

while read -r line; do
    echo "Read: $line"
done < databases.txt

check_file() {
    local file="$1"
    [[ -s "$file" ]]
}
```

## Exit codes

| Code | Meaning |
|---|---|
| `0` | Success |
| `1` to `125` | Failure. You choose the meaning. |
| `126`, `127` | Found but can't be run, not found |
| `130` | Stopped with Ctrl+C |

End a script with `exit 1` if it found a problem. `cron` and monitoring can then react.

## Calling PostgreSQL

```bash
size=$(psql -X -At -v ON_ERROR_STOP=1 -d shop -c "SELECT pg_database_size('shop')")
```

| Option | Why in scripts |
|---|---|
| `-X` | Ignores your personal `.psqlrc` |
| `-A -t` | Prints only the value, without a table frame |
| `-v ON_ERROR_STOP=1` | A file or script with an SQL error returns an exit code other than `0`. Without it, `psql -f` returns `0`. |
| `-w` | Never asks for a password, so that the script can't hang |

Store passwords in `~/.pgpass` with permission `600`, never in the script:

```text
hostname:port:database:username:password
```

To use a variable as a value in SQL, let `psql` add the quotes. This only works with input, not with `-c`:

```bash
psql -X -At -v name="$name" -d shop <<'SQL'
SELECT count(*) FROM library.loans WHERE member = :'name';
SQL
```

## Cron times

```text
minute(0-59) hour(0-23) day(1-31) month(1-12) weekday(0-7, 0 and 7 are Sunday) command
```

| Fields | When |
|---|---|
| `*/10 * * * *` | Every 10 minutes |
| `30 2 * * *` | Every day at 02:30 |
| `0 7 * * 1-5` | Monday to Friday at 07:00 |
| `0 0 1 * *` | On the first day of each month |

If you set both the day and the weekday, the job runs when **either** matches.

| Command | What it does |
|---|---|
| `crontab -l` | Lists your jobs |
| `crontab -e` | Edits them |
| `crontab -r` | **Deletes all of them, without asking** |

## Finding mistakes

| Command | What it does |
|---|---|
| `bash -n script.sh` | Checks the syntax without running anything |
| `bash -x script.sh` | Shows each command as it runs. Can show secrets. |
| `shellcheck script.sh` | Finds common mistakes, such as missing quotes |

| Error | Usual cause |
|---|---|
| `Permission denied` | `chmod +x script.sh` is missing |
| `command not found` for `name` | Spaces around `=` |
| `$'\r': command not found` | The file was saved on Windows. Convert it with `dos2unix`. |
| `unbound variable` | A typing error, or a missing argument |

## Sources

- [The Linux Command Line](https://linuxcommand.org/tlcl.php), a free book
- [ShellCheck](https://www.shellcheck.net/)
- [crontab format](https://man7.org/linux/man-pages/man5/crontab.5.html)
- [psql](https://www.postgresql.org/docs/18/app-psql.html), [Password file](https://www.postgresql.org/docs/18/libpq-pgpass.html)
