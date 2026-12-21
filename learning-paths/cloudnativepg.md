---
description: A step-by-step path from a first PostgreSQL cluster on Kubernetes to running CloudNativePG in production.
owner: Claude
status: draft
level: intermediate
topics: [cloudnativepg, postgresql]
last_reviewed:
---

# CloudNativePG learning path

CloudNativePG is an operator that runs PostgreSQL on Kubernetes. You describe the cluster you want in a file, and the operator creates it, replaces failed instances, and keeps it running. You still need to know PostgreSQL, because the operator does not tune queries or design tables.

## Who this is for

Database engineers who know PostgreSQL and will run it on Kubernetes.

## Prerequisites

- Stages 1 to 5 of the [PostgreSQL DBA learning path](postgresql-dba.md), or equal experience. Read its stage 7 before you start stage 3 here.
- Docker on your computer, with 8 GB of free memory
- A mentor who reviews your work at the end of each stage

## What you will be able to do

- Explain what the operator does, and what stays your job
- Create, change, and upgrade a cluster from files in Git
- Back up to object storage, and restore
- Test and explain a failover

## The stages

| Stage | Focus | Level |
|---|---|---|
| [1](#stage-1-kubernetes-basics) | Kubernetes basics | Beginner |
| [2](#stage-2-your-first-postgresql-cluster) | Your first PostgreSQL cluster | Beginner |
| [3](#stage-3-failover-and-backup) | Failover and backup | Intermediate |
| [4](#stage-4-production-setup) | Production setup | Intermediate |
| [5](#stage-5-upgrades-and-migration) | Upgrades and migration | Advanced |

> **Practice only on a local test cluster**, such as [kind](https://kind.sigs.k8s.io/), never on a shared Kubernetes cluster.

## Stage 1: Kubernetes basics

| Topic | What to learn | Resource |
|---|---|---|
| Core objects | Pods, services, secrets, and `kubectl` | [Kubernetes basics](https://kubernetes.io/docs/tutorials/kubernetes-basics/) |
| Storage | Why data must live outside the pod | [Persistent volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/) |
| Operators | Software that looks after other software | [Operator pattern](https://kubernetes.io/docs/concepts/extend-kubernetes/operator/) |
| Debugging | Read events and logs | [Monitoring and debugging](https://kubernetes.io/docs/tasks/debug/) |

**Practice:** create a local cluster with kind. Run a pod that writes to a persistent volume, delete the pod, and start it again.

**You are done when** the data is still there, and you can explain why.

## Stage 2: Your first PostgreSQL cluster

| Topic | What to learn | Resource |
|---|---|---|
| Terms | The words used in Kubernetes and PostgreSQL. `Cluster` means different things. | [Before you start](https://cloudnative-pg.io/docs/current/before_you_start) |
| Quickstart | Install the operator, and create a cluster | [Quickstart](https://cloudnative-pg.io/docs/current/quickstart) |
| Plugin | See the state with `kubectl cnpg status` | [kubectl plugin](https://cloudnative-pg.io/docs/current/kubectl-plugin) |
| Connections | Use the read-write service `-rw` or the read-only service `-ro`, never a pod address | [Connect an application](https://cloudnative-pg.io/docs/current/applications) |
| Settings | Change `postgresql.conf` through the cluster file | [PostgreSQL configuration](https://cloudnative-pg.io/docs/current/postgresql_conf) |

**Practice:** create a cluster with three instances, connect with `psql`, and change one setting in the file.

**You are done when** you can show which instance is the primary, and prove that the setting changed without editing a file on a server.

## Stage 3: Failover and backup

Replicas are not a backup: a wrong `DELETE` reaches them too. You need both.

| Topic | What to learn | Resource |
|---|---|---|
| Architecture | How instances spread over nodes and zones | [Architecture](https://cloudnative-pg.io/docs/current/architecture) |
| Replication | Asynchronous or synchronous | [Replication](https://cloudnative-pg.io/docs/current/replication) |
| Failover | What happens when the primary is lost | [Automated failover](https://cloudnative-pg.io/docs/current/failover) |
| Backup | Base backups and WAL archiving to object storage, or volume snapshots | [Backup](https://cloudnative-pg.io/docs/current/backup) |
| Barman Cloud plugin | Use this for object storage. The older built-in support is removed in CloudNativePG 1.32. | [Barman Cloud plugin](https://cloudnative-pg.io/plugin-barman-cloud/docs/intro/) |
| Recovery | A restore always creates a new cluster | [Recovery](https://cloudnative-pg.io/docs/current/recovery) |

**Practice:** delete the primary pod while `pgbench` is running. Then drop a table, and recover it into a new cluster to just before the mistake.

**You are done when** you can say how long the failover and the recovery took, and whether any data was lost.

## Stage 4: Production setup

| Topic | What to learn | Resource |
|---|---|---|
| Resources | Memory and CPU requests and limits | [Resource management](https://cloudnative-pg.io/docs/current/resource_management) |
| Placement and storage | Keep instances on separate nodes, and choose suitable storage | [Scheduling](https://cloudnative-pg.io/docs/current/scheduling), [Storage](https://cloudnative-pg.io/docs/current/storage) |
| Security | Permissions, network rules, and certificates | [Security](https://cloudnative-pg.io/docs/current/security), [Certificates](https://cloudnative-pg.io/docs/current/certificates) |
| Pooling | Run PgBouncer with a `Pooler` | [Connection pooling](https://cloudnative-pg.io/docs/current/connection_pooling) |
| Monitoring | Metrics for Prometheus, and useful alerts | [Monitoring](https://cloudnative-pg.io/docs/current/monitoring) |

**Practice:** add a pooler, memory limits, and monitoring to your cluster. Put every file in Git.

**You are done when** you can delete everything, rebuild it from Git and a backup, and see its metrics.

## Stage 5: Upgrades and migration

| Topic | What to learn | Resource |
|---|---|---|
| Operator upgrades | Read the release notes first, because an upgrade can restart your clusters | [Installation and upgrades](https://cloudnative-pg.io/docs/current/installation_upgrade) |
| Rolling updates | How instances restart one by one | [Rolling updates](https://cloudnative-pg.io/docs/current/rolling_update) |
| Major versions | The ways to move to a new PostgreSQL version | [PostgreSQL upgrades](https://cloudnative-pg.io/docs/current/postgres_upgrades) |
| Migration | Import an existing database | [Import databases](https://cloudnative-pg.io/docs/current/database_import), [Logical replication](https://cloudnative-pg.io/docs/current/logical_replication) |
| Faults | Find out what is wrong | [Troubleshooting](https://cloudnative-pg.io/docs/current/troubleshooting), [Failure modes](https://cloudnative-pg.io/docs/current/failure_modes) |

**Practice:** import a database from your own PostgreSQL VM. Then upgrade a test cluster to a newer major version.

**You are done when** the row counts match, and you can say how long each step stopped writes.

## Final project

Build a small production-like system, and present it to the team:

- A three-instance cluster defined in Git, with instances on separate nodes
- Backups to object storage, and a successful restore test
- A pooler, monitoring, and alerts for replication lag and disk space
- One page on why this database belongs on Kubernetes and not on a VM or a managed service

Your mentor then causes a fault without warning. Find it, fix it, and write down what happened.

## Evidence of completion

Keep your work in a Git repository, **without passwords or keys**. Copy this checklist there, and let your mentor tick each item:

- [ ] Stage 1: data that survives a deleted pod
- [ ] Stage 2: a three-instance cluster, and a changed setting
- [ ] Stage 3: a timed failover, and a point-in-time recovery
- [ ] Stage 4: a cluster rebuilt from Git
- [ ] Stage 5: an import, and a major upgrade
- [ ] Final project: presented, and the fault resolved

## Next steps

- Keep a second cluster in another region: [Replica clusters](https://cloudnative-pg.io/docs/current/replica_cluster)
- Finish stages 6 to 8 of the [PostgreSQL DBA learning path](postgresql-dba.md)
