---
description: Reserve and enable Linux huge pages for PostgreSQL 18 shared memory on RHEL.
owner: Claude
status: draft
level: advanced
topics: [postgresql, rhel, configuration, performance]
last_reviewed:
---

# Enable huge pages for PostgreSQL

**Use case:** a dedicated server has a large `shared_buffers`, about 8 GB or more, and you want to reduce the cost of managing that memory.

**Outcome:** PostgreSQL's shared memory uses huge pages.

> **Status: draft.** Written for PostgreSQL 18 on RHEL. These steps follow the official documentation and have not been run. Validate on a test system before production use.

## Scope and prerequisites

- `shared_buffers` has its final value: see [Size memory and connections](postgresql-size-memory-and-connections.md)
- `sudo` rights, and approval to restart the service
- PGDG packages (service `postgresql-18`)

## 1. Ask PostgreSQL how many it needs

```sql
SHOW shared_memory_size_in_huge_pages;
```

## 2. Reserve them

Reserve slightly more than that number. For example, if the result is `4300`:

```bash
echo 'vm.nr_hugepages = 4400' | sudo tee /etc/sysctl.d/90-postgresql.conf
sudo sysctl --system
grep HugePages_Total /proc/meminfo
```

The last command should show `4400`. If the number is lower, memory is too fragmented. Reboot the server, so that the pages are reserved at startup.

## 3. Restart PostgreSQL

> **Warning:** a restart disconnects all sessions. Use an approved maintenance window.

```bash
sudo systemctl restart postgresql-18
```

## 4. Validate

```sql
SHOW huge_pages_status;
```

This should return `on`. If it returns `off`, PostgreSQL could not get enough huge pages and used normal ones instead. Check the numbers from steps 1 and 2.

## Risks and recovery notes

- Reserved huge pages are **not available to other programs**. Reserving far too many can leave the system short of memory.
- Repeat these steps whenever you change `shared_buffers` or `max_connections`.
- To undo this, delete `/etc/sysctl.d/90-postgresql.conf`, run `sudo sysctl -w vm.nr_hugepages=0`, and restart PostgreSQL.

## Related

- [Processes and memory](../explanations/postgresql-processes-and-memory.md)
- [Official documentation: Linux huge pages](https://www.postgresql.org/docs/18/kernel-resources.html#LINUX-HUGE-PAGES)
