---
description: Split a 900 GB log table into monthly partitions with pg_partman, so that old data can be removed in seconds.
owner: Example DBA
status: completed
started: 2026-09-07
ended: 2026-11-20
topics: [postgresql, performance, storage]
---

# Partition the API request log with pg_partman

> **This is a fictional example.** It shows how to fill in the [project template](../../templates/project.md). The people, dates, and results are invented.

## Summary

The table that logs all API requests had grown to 900 GB, and deleting old rows took six hours every night. The team replaced it with a table partitioned by month and managed by pg_partman. Old data is now removed in under a second, and the table is half the size.

## Team

| Name | Role and contribution |
|---|---|
| Example DBA | Designed and carried out the migration |
| Example Developer | Checked the application's queries |

## Situation

The customer API writes one row to `api_request_log` for every request. The table runs on PostgreSQL 18 with one standby, and grows by 35 GB per month. Data must be kept for 12 months.

## Problem

The nightly delete job could not keep up. The table held 26 months of data instead of 12, and the disk would have been full in five months.

## Objectives and success criteria

| Objective | Measure | Before | Target | Result |
|---|---|---|---|---|
| Remove old data quickly | Time to remove old data | 6 hours per night | Under 1 minute per month | Under 1 second: **met** |
| Use less disk space | Table size with indexes | 900 GB | Under 500 GB | 450 GB: **met** |
| Faster backups | Full backup | 5 hours | Under 3 hours | 3 hours 20 minutes: **missed** |

## Scope

**Included:**

- Partitioning the table, and moving the last 12 months of data
- Creating and removing partitions automatically

**Not included:**

- Other large tables. We wanted experience with one table first.

**Constraints:**

- The application may be interrupted for one minute at most.

## Plan

| Phase | Outcome |
|---|---|
| 1. Test | Migration rehearsed on a copy |
| 2. Switch | New rows go to the partitioned table |
| 3. Move | The last 12 months are in the new table |
| 4. Clean up | Old table and delete job removed |

**Main risks:**

| Risk | What we do about it |
|---|---|
| Moving the data overloads the standby | Move small batches, and watch the replication lag |

## Decisions

### D1: Use monthly partitions managed by pg_partman

- **Date:** 2026-09-10
- **Status:** accepted
- **Decided by:** DBA team
- **Context:** Deleting rows one by one could not keep up with the growth.
- **Options:** (1) tune the delete job, (2) partitions with our own scripts, (3) partitions with pg_partman
- **Reason:** Dropping a partition takes almost no time. pg_partman already does what our own scripts would have to do.
- **Consequences:** The primary key must include the date. We depend on an extension that needs updates.

### D2: Move the data in batches of one day

- **Date:** 2026-09-24
- **Status:** replaced by D3
- **Decided by:** DBA team
- **Context:** The old data has to be copied while the system is in use.
- **Options:** (1) one day, (2) six hours
- **Reason:** One day took only two minutes in the test.
- **Consequences:** The move should take one night.

### D3: Move the data in batches of six hours

- **Date:** 2026-10-14
- **Status:** accepted, replaces D2
- **Decided by:** DBA team
- **Context:** On the first night, the standby fell 25 minutes behind.
- **Options:** (1) continue and accept the lag, (2) smaller batches with a pause between them
- **Reason:** The standby protects us if the primary fails. Speed was not worth that risk.
- **Consequences:** The move took four nights, but the lag stayed under 2 minutes.

## Actions

| Date | What happened |
|---|---|
| 2026-09-18 | Tested the migration on a copy. Two slow queries were corrected. |
| 2026-10-13 | Switched the tables, with four seconds of interruption. Stopped moving data because of the lag (D3). |
| 2026-10-19 | All data moved, and row counts checked. |
| 2026-11-01 | pg_partman dropped the first old partition by itself. |
| 2026-11-16 | Removed the old table and the delete job, after a final backup. |

## Results

Old data now disappears automatically, and nobody has to watch a nightly job. The backup target was missed, because two other large tables turned out to take up most of the time.

## Lessons learned

| What happened | What we would do next time |
|---|---|
| The standby fell behind, which the test had not shown. | Test on an environment that has a standby. |
| We promised faster backups based on an assumption. | Measure what takes the time before setting a target. |

## Handover

- **Owner of the result:** DBA team
- **Systems and repositories:** The `api` database. Settings are in the table `partman.part_config`.
- **Procedures and guides:** [pg_partman documentation](https://github.com/pgpartman/pg_partman)
- **Known problems and open work:** Partition the two other large tables.
- **Review or end-of-support dates:** PostgreSQL 18 is supported until November 2030.
