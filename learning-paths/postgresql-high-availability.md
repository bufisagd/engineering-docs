---
description: A specialization path for keeping PostgreSQL 18 available, and recovering it when something fails.
owner: Claude
status: draft
level: intermediate
topics: [postgresql, high-availability, replication]
last_reviewed:
---

# PostgreSQL high availability specialization

This path teaches you to design a database that survives failures, and to prove that it does. It covers replication, backup, automatic failover, and disaster recovery.

Monitoring, automation, and incident work belong to the [DBRE](postgresql-dbre.md) path.

## Who this is for

DBAs who are responsible for systems that must not stop or lose data.

## Prerequisites

- Stages 1 to 7 of the [PostgreSQL DBA learning path](postgresql-dba.md), or equal experience
- A computer that can run five small VMs
- A mentor who reviews your work at the end of each stage

## What you will be able to do

- Turn business needs into recovery targets
- Choose a replication design, and explain what it can lose
- Restore any backup, and prove that it is complete
- Run Patroni, and prevent two primaries
- Plan and rehearse the loss of a whole site

## The stages

| Stage | Focus | Level |
|---|---|---|
| [1](#stage-1-targets-and-failures) | Targets and failures | Intermediate |
| [2](#stage-2-replication-in-depth) | Replication in depth | Intermediate |
| [3](#stage-3-backup-and-recovery-in-depth) | Backup and recovery in depth | Intermediate |
| [4](#stage-4-automatic-failover) | Automatic failover | Advanced |
| [5](#stage-5-disaster-recovery) | Disaster recovery | Advanced |

> **Practice only on your own computer or VMs**, with invented data, never on shared or production servers.

## Stage 1: Targets and failures

More availability costs more money and more complexity. Start with what the business needs.

| Topic | What to learn | Resource |
|---|---|---|
| Targets | RPO: how much data you may lose. RTO: how long you may be down. | [Contingency planning guide (NIST)](https://csrc.nist.gov/pubs/sp/800/34/r1/upd1/final) |
| Risk | Why 100% is the wrong target | [Embracing risk](https://sre.google/sre-book/embracing-risk/) |
| Options | Compare the ways to keep a copy | [High availability overview](https://www.postgresql.org/docs/18/high-availability.html) |

**Practice:** take one real system. List ten things that can fail, from a disk to a human mistake. Write down the RPO and RTO for each one, as it is today.

**You are done when** the owner of the system has agreed to the targets, and you know which ones you cannot meet yet.

## Stage 2: Replication in depth

| Topic | What to learn | Resource |
|---|---|---|
| Streaming | Build and monitor standbys | [Set up a streaming standby](../knowledge/how-to/postgresql-set-up-streaming-standby.md), [Log-shipping standbys](https://www.postgresql.org/docs/18/warm-standby.html) |
| Synchronous | What each level of `synchronous_commit` protects, and what it costs | [Replication settings](https://www.postgresql.org/docs/18/runtime-config-replication.html) |
| Slots | Protect the standby without filling the primary's disk | [Diagnose WAL growth](../knowledge/how-to/postgresql-diagnose-wal-growth.md) |
| Return of an old primary | Rejoin it without a full copy | [pg_rewind](https://www.postgresql.org/docs/18/app-pgrewind.html) |

**Practice:** measure write speed with asynchronous and synchronous replication. Then stop the synchronous standby, and see what happens to writes.

**You are done when** you can explain why one synchronous standby can make a system less available, and how to avoid that.

## Stage 3: Backup and recovery in depth

Replicas copy mistakes within seconds. Only a backup lets you go back. A backup counts only after you have restored it.

| Topic | What to learn | Resource |
|---|---|---|
| Continuous archiving | Base backups, WAL, timelines | [Continuous archiving](https://www.postgresql.org/docs/18/continuous-archiving.html) |
| Tools | Retention, encryption, and parallel work | [pgBackRest](https://pgbackrest.org/user-guide-rhel.html) |
| Built-in incremental backup | Combine backups into one that you can restore | [pg_combinebackup](https://www.postgresql.org/docs/18/app-pgcombinebackup.html) |
| Checks | Test files and data for corruption | [pg_verifybackup](https://www.postgresql.org/docs/18/app-pgverifybackup.html), [amcheck](https://www.postgresql.org/docs/18/amcheck.html) |

**Practice:** write a script that restores the newest backup on another server every week, checks it, and reports the time it took.

**You are done when** the script has run twice without help, and it reports a failure when you damage a backup on purpose.

## Stage 4: Automatic failover

The hard part is not starting a new primary. It is making sure that the old one has stopped.

| Topic | What to learn | Resource |
|---|---|---|
| Patroni | How it chooses a leader | [Patroni](https://patroni.readthedocs.io/en/latest/), [Replication modes](https://patroni.readthedocs.io/en/latest/replication_modes.html) |
| etcd | Why you need three or five members, and what happens without a majority | [etcd FAQ](https://etcd.io/docs/latest/faq/), [DCS failsafe mode](https://patroni.readthedocs.io/en/latest/dcs_failsafe_mode.html) |
| Routing | Send clients to the current primary | [HAProxy](https://docs.haproxy.org/) |
| Daily work | Switchover, restart, and maintenance | [patronictl](https://patroni.readthedocs.io/en/latest/patronictl.html), [Pause mode](https://patroni.readthedocs.io/en/latest/pause.html) |

**Practice:** build a three-node Patroni cluster with three etcd members and HAProxy. While `pgbench` is writing, test each of these: kill PostgreSQL, turn off a server, cut its network, and stop etcd.

**You are done when** there were never two primaries, and you have a table of downtime and lost data for each test.

## Stage 5: Disaster recovery

| Topic | What to learn | Resource |
|---|---|---|
| Second site | A standby cluster in another place | [Standby cluster](https://patroni.readthedocs.io/en/latest/standby_cluster.html), [Several data centers](https://patroni.readthedocs.io/en/latest/ha_multi_dc.html) |
| Logical replication | Keep subscribers working after a failover | [Logical replication failover](https://www.postgresql.org/docs/18/logical-replication-failover.html) |
| Plan | Who decides, who acts, and in which order | [Contingency planning guide (NIST)](https://csrc.nist.gov/pubs/sp/800/34/r1/upd1/final) |

**Practice:** add a standby cluster that acts as a second site. Turn off the whole first site, and move the service. Then move it back.

**You are done when** a colleague who did not write the plan can follow it, and you know the real RPO and RTO.

## Final project

Build a small production-like system, and present it to the team:

- A written design, with RPO and RTO for each kind of failure
- A Patroni cluster, a second site, and tested backups
- Procedures for switchover, failover, and restore, with the sections required in [`runbook/procedures/`](../runbook/procedures/README.md)
- A table of test results, compared with the targets

Your mentor then causes two faults, one after the other. Find them, fix them, and write down what happened.

## Evidence of completion

Keep your work in a Git repository, **without passwords or keys**. Copy this checklist there, and let your mentor tick each item:

- [ ] Stage 1: agreed targets for one system
- [ ] Stage 2: two replication modes compared
- [ ] Stage 3: an automatic restore test
- [ ] Stage 4: a failover table without two primaries
- [ ] Stage 5: a second site tested in both directions
- [ ] Final project: presented, and both faults resolved

## Next steps

- Combine with [DBRE](postgresql-dbre.md), so that the system is also monitored and built from code
- See the same ideas on Kubernetes: [CloudNativePG](cloudnativepg.md)
