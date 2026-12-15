# Operations Runbook

This section contains the team's operational expectations and repeatable operational knowledge.

It is intended to help engineers perform work consistently and safely.

## Categories

| Category | Purpose |
|---|---|
| Procedures | Describe an approved repeatable process |
| Troubleshooting | Help diagnose a symptom or failure |

## Standards

Standards define what the team expects and why. State the scope, owner, approval status, and exceptions process. Standards should not be confused with informal suggestions.

## Procedures

Procedures describe how to perform a repeatable task. Include prerequisites, permissions, steps, expected results, validation, risks, and recovery or rollback guidance.

A procedure must be reviewed and approved before it is treated as an authorized operational instruction. Include the applicable environment and version.

## Troubleshooting

Troubleshooting guides start with a symptom and help the reader investigate safely. Include diagnostic commands, how to interpret results, likely causes, safe next steps, and escalation criteria.

## Safety

Never place secrets in command examples. Use placeholders. Clearly mark destructive commands, privilege requirements, service impact, approval requirements, and recovery limitations. When in doubt, make the document diagnostic-only and link to the authorized change procedure.

## Table of Contents

### Procedures

| Document | About |
|---|---|
| [Install PostgreSQL on RHEL](procedures/postgresql-install-on-rhel.md) | Install PostgreSQL 18 on a RHEL server, open it to one application network, and verify the result. |

### Troubleshooting

| Document | About |
|---|---|
| [PostgreSQL service does not start](troubleshooting/postgresql-service-does-not-start.md) | Find out why the PostgreSQL 18 service on RHEL does not start or keeps restarting, and fix it safely. |
| [PostgreSQL connection fails](troubleshooting/postgresql-connection-fails.md) | Find out why a client cannot connect to PostgreSQL 18, using the exact error message, and fix it safely. |
