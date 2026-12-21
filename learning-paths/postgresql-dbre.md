---
description: A specialization path for running PostgreSQL 18 with service targets, code, monitoring, and good incident habits.
owner: Claude
status: draft
level: intermediate
topics: [postgresql, automation, monitoring]
last_reviewed:
---

# Database reliability engineering (DBRE) specialization

Database reliability engineering (DBRE) applies software engineering to database operations. You set a target for reliability, build servers from code, and remove manual work. Most of it applies to any database.

Replication, failover, and backup design belong to the [high availability](postgresql-high-availability.md) path.

## Who this is for

DBAs who look after many databases, or who want to spend less time on repeated work.

## Prerequisites

- Stages 1 to 7 of the [PostgreSQL DBA learning path](postgresql-dba.md), or equal experience
- Git, and basic scripting in Bash or Python
- A computer that can run three small VMs
- A mentor who reviews your work at the end of each stage

## What you will be able to do

- Define and measure a service level objective (SLO)
- Send alerts only when a person must act
- Build a database server from code
- Test and deliver changes through a pipeline
- Lead an incident, and learn from it

## The stages

| Stage | Focus | Level |
|---|---|---|
| [1](#stage-1-service-targets) | Service targets | Intermediate |
| [2](#stage-2-monitoring-and-alerts) | Monitoring and alerts | Intermediate |
| [3](#stage-3-databases-as-code) | Databases as code | Intermediate |
| [4](#stage-4-safe-delivery) | Safe delivery | Advanced |
| [5](#stage-5-incidents-and-learning) | Incidents and learning | Advanced |

> **Practice only on your own computer or VMs**, with invented data, never on shared or production servers.

## Stage 1: Service targets

| Topic | What to learn | Resource |
|---|---|---|
| SLOs | Measure what users notice, and agree on a target | [Service level objectives](https://sre.google/sre-book/service-level-objectives/), [Implementing SLOs](https://sre.google/workbook/implementing-slos/) |
| Error budget | How much failure is acceptable before you stop making changes | [Embracing risk](https://sre.google/sre-book/embracing-risk/) |
| Toil | Manual, repeated work that grows with the system | [Eliminating toil](https://sre.google/sre-book/eliminating-toil/) |

**Practice:** write two SLOs for one database, for example on availability and response time. Then record your manual work for one week.

**You are done when** the users of the database agree with the SLOs, and you know your three largest sources of toil.

## Stage 2: Monitoring and alerts

| Topic | What to learn | Resource |
|---|---|---|
| What to watch | Latency, traffic, errors, and saturation | [Monitoring distributed systems](https://sre.google/sre-book/monitoring-distributed-systems/) |
| Metrics | Collect and store PostgreSQL metrics | [Prometheus](https://prometheus.io/docs/introduction/overview/), [postgres_exporter](https://github.com/prometheus-community/postgres_exporter) |
| Dashboards | Show the state on one page | [Grafana](https://grafana.com/docs/grafana/latest/) |
| Alerts | Alert on what users feel, not on every cause | [Alerting practices](https://prometheus.io/docs/practices/alerting/), [Alerting on SLOs](https://sre.google/workbook/alerting-on-slos/) |

**Practice:** monitor a test server. Create alerts for your SLOs, disk space, replication lag, old transactions, and failed backups. Cause each problem once.

**You are done when** every alert fired, each one links to a runbook, and nothing else fired.

## Stage 3: Databases as code

| Topic | What to learn | Resource |
|---|---|---|
| Ansible | Install and configure servers | [Getting started](https://docs.ansible.com/projects/ansible/latest/getting_started/index.html), [PostgreSQL collection](https://docs.ansible.com/projects/ansible/latest/collections/community/postgresql/index.html) |
| Terraform | Create cloud resources, and roles and databases | [Tutorials](https://developer.hashicorp.com/terraform/tutorials), [PostgreSQL provider](https://registry.terraform.io/providers/cyrilgdn/postgresql/latest/docs) |
| Secrets | Keep passwords out of the code | [Vault database secrets](https://developer.hashicorp.com/vault/docs/secrets/databases/postgresql) |

**Practice:** write a playbook for the steps in [Set up PostgreSQL on RHEL](../knowledge/tutorials/postgresql/stage-1/setup-on-rhel.md). Run it twice, delete the server, and build it again.

**You are done when** the second run changes nothing, and a colleague can build the same server without your help.

## Stage 4: Safe delivery

| Topic | What to learn | Resource |
|---|---|---|
| Pipelines | Run checks on every pull request | [GitHub Actions](https://docs.github.com/en/actions) |
| Schema checks | Find dangerous changes before they are merged | [Squawk](https://squawkhq.com/docs/) |
| Automation | Remove toil, but stop safely when something looks wrong | [Eliminating toil](https://sre.google/sre-book/eliminating-toil/) |

**Practice:** build a pipeline that starts an empty PostgreSQL, applies all schema changes, and checks them. Then automate your largest source of toil.

**You are done when** the pipeline stops a dangerous change, and you can show how many hours the automation saves. The [data modeling](postgresql-data-modeling.md) path explains which changes are dangerous.

## Stage 5: Incidents and learning

| Topic | What to learn | Resource |
|---|---|---|
| Response | Clear roles, and one person who coordinates | [Managing incidents](https://sre.google/sre-book/managing-incidents/) |
| Review | Look for causes in the system, not for someone to blame | [Postmortem culture](https://sre.google/sre-book/postmortem-culture/) |
| Experiments | Cause small failures on purpose, to find weak points | [Principles of chaos engineering](https://principlesofchaos.org/) |
| Dependencies | Check regularly that your tools are maintained, and know the alternative | [PostgreSQL versioning policy](https://www.postgresql.org/support/versioning/) |

**Practice:** plan a practice incident with your team on a test system. Change roles halfway. Write a review with actions, owners, and dates.

**You are done when** every action has an owner, and at least one is finished.

## Final project

Build a small production-like system, and present it to the team:

- A database service built completely from code
- SLOs, a dashboard, and alerts that link to runbooks
- A pipeline that checks every change
- A report on toil: before, after, and what comes next

Your mentor then causes a fault without warning. You may use only your alerts and dashboards to notice it. Find it, fix it, and write down what happened.

## Evidence of completion

Keep your work in a Git repository, **without passwords or keys**. Copy this checklist there, and let your mentor tick each item:

- [ ] Stage 1: two agreed SLOs, and a toil list
- [ ] Stage 2: alerts tested one by one
- [ ] Stage 3: a server rebuilt from code
- [ ] Stage 4: a dangerous change stopped, and toil removed
- [ ] Stage 5: a practice incident, and its review
- [ ] Final project: presented, and the fault resolved

## Next steps

- Combine with [high availability](postgresql-high-availability.md). Together they cover most of a reliability role.
- Read the [Google SRE books](https://sre.google/books/), which are free online
- Apply the same ideas on Kubernetes: [CloudNativePG](cloudnativepg.md)
