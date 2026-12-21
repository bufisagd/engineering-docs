---
description: A specialization path for protecting data in PostgreSQL 18, and proving that it is protected.
owner: Claude
status: draft
level: intermediate
topics: [postgresql, security]
last_reviewed:
---

# PostgreSQL security and compliance specialization

Security means protecting the data. Compliance means proving it to someone else. This path teaches both for PostgreSQL 18, and the principles apply to any database.

It does not give legal advice. Your legal or compliance team decides which rules apply to you.

## Who this is for

DBAs who work with personal, financial, or other sensitive data.

## Prerequisites

- Stages 1 to 5 of the [PostgreSQL DBA learning path](postgresql-dba.md), or equal experience
- A contact in your security or compliance team
- A mentor who reviews your work at the end of each stage

## What you will be able to do

- Know which data needs protection, and from whom
- Set up central login without shared passwords
- Give each user only the access they need
- Encrypt, mask, and audit sensitive data
- Prepare for an audit, and respond to a leak

## The stages

| Stage | Focus | Level |
|---|---|---|
| [1](#stage-1-know-the-risks) | Know the risks | Intermediate |
| [2](#stage-2-login-and-secrets) | Login and secrets | Intermediate |
| [3](#stage-3-access-control) | Access control | Intermediate |
| [4](#stage-4-encryption-masking-and-auditing) | Encryption, masking, and auditing | Advanced |
| [5](#stage-5-compliance-and-response) | Compliance and response | Advanced |

> **Test only systems that you are allowed to test.** Use invented data, and never put real findings about production systems in this repository.

## Stage 1: Know the risks

| Topic | What to learn | Resource |
|---|---|---|
| Data | Find sensitive data, and decide how strictly to protect it | [What is GDPR?](https://gdpr.eu/what-is-gdpr/) |
| Threats | Who could attack, how, and what you do about it | [Threat modeling](https://cheatsheetseries.owasp.org/cheatsheets/Threat_Modeling_Cheat_Sheet.html) |
| Baseline | Compare a server with a standard | [CIS PostgreSQL Benchmark](https://www.cisecurity.org/benchmark/postgresql), [Database security](https://cheatsheetseries.owasp.org/cheatsheets/Database_Security_Cheat_Sheet.html) |
| Updates | Follow security fixes, and install them quickly | [PostgreSQL security](https://www.postgresql.org/support/security/) |

**Practice:** check a test server against the CIS benchmark. For each failed item, write down whether you fix it, or why you accept it.

**You are done when** you have a list of risks in order of importance, and your security contact agrees.

## Stage 2: Login and secrets

| Topic | What to learn | Resource |
|---|---|---|
| Rules | Strict `pg_hba.conf`, and SCRAM. MD5 passwords are deprecated in version 18. | [Client authentication](https://www.postgresql.org/docs/18/client-authentication.html) |
| Central login | LDAP, Kerberos, or OAuth (new in version 18) | [LDAP](https://www.postgresql.org/docs/18/auth-ldap.html), [GSSAPI](https://www.postgresql.org/docs/18/gssapi-auth.html), [OAuth](https://www.postgresql.org/docs/18/auth-oauth.html) |
| Certificates | Encrypt connections, and check who is on the other side | [SSL](https://www.postgresql.org/docs/18/ssl-tcp.html) |
| Secrets | Passwords that expire by themselves | [Vault](https://developer.hashicorp.com/vault/docs/secrets/databases/postgresql), [OpenBao](https://openbao.org/docs/secrets/databases/postgresql/) |

**Practice:** connect a test server to a central login service. Give one application a password that changes automatically.

**You are done when** nobody shares an account, and a person who leaves the company loses access in one step.

## Stage 3: Access control

| Topic | What to learn | Resource |
|---|---|---|
| Roles | Separate owner, application, read-only, and admin roles | [Roles](https://www.postgresql.org/docs/18/user-manag.html), [Predefined roles](https://www.postgresql.org/docs/18/predefined-roles.html) |
| Privileges | Default privileges, and the `public` schema | [Privileges](https://www.postgresql.org/docs/18/ddl-priv.html) |
| Rows | Show each user only their own rows | [Row security policies](https://www.postgresql.org/docs/18/ddl-rowsecurity.html) |
| Functions | Use `SECURITY DEFINER` safely | [Function security](https://www.postgresql.org/docs/18/perm-functions.html) |
| SQL injection | Help developers to prevent it | [Prevention](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html) |

**Practice:** design roles for an application with three kinds of users. Then log in as each one, and try to read or change what they should not.

**You are done when** every attempt failed, and you can produce a list of who can access each sensitive table.

## Stage 4: Encryption, masking, and auditing

| Topic | What to learn | Resource |
|---|---|---|
| Encryption | What disk, connection, and column encryption each protect against. Core PostgreSQL 18 does not encrypt its data files. | [Encryption options](https://www.postgresql.org/docs/18/encryption-options.html), [pgcrypto](https://www.postgresql.org/docs/18/pgcrypto.html) |
| Masking | Hide personal data in test copies | [PostgreSQL Anonymizer](https://postgresql-anonymizer.readthedocs.io/en/stable/) |
| Auditing | Record who read or changed what | [pgAudit](https://github.com/pgaudit/pgaudit) |
| Protect the records | Send logs to a system that the DBA cannot change | [Error reporting and logging](https://www.postgresql.org/docs/18/runtime-config-logging.html) |

**Practice:** create a masked copy of a database for developers. Then audit every read of one sensitive table, including reads by administrators.

**You are done when** a colleague cannot recover the real data from the copy, and the audit log shows your own reads too.

## Stage 5: Compliance and response

| Topic | What to learn | Resource |
|---|---|---|
| Rules | Which laws and standards apply. Ask your legal team. | [GDPR checklist](https://gdpr.eu/checklist/), [PCI DSS](https://www.pcisecuritystandards.org/standards/pci-dss/) |
| Evidence | Collect proof automatically, not in the week before the audit | [CIS PostgreSQL Benchmark](https://www.cisecurity.org/benchmark/postgresql) |
| Keeping and deleting | Delete data on time, and know what stays in backups | [What is GDPR?](https://gdpr.eu/what-is-gdpr/) |
| Response | What to do after a leak: contain, investigate, inform | [Incident response (NIST)](https://csrc.nist.gov/pubs/sp/800/61/r3/final) |

**Practice:** write a script that reports access rights, superusers, unencrypted connections, and the installed version every month. Then practice a leaked password with your security contact.

**You are done when** the report needs no manual work, and you know who must be told about a leak, and how quickly.

## Final project

Build a small production-like system, and present it to the team:

- A server that meets the CIS benchmark, with a reason for each exception
- Separate roles, central login, and an audit log that the DBA cannot change
- A masked copy for developers
- A folder of evidence that an auditor could read without your help

Your mentor then adds a hidden weakness, such as an extra privilege or a weak login rule. Find it, fix it, and write down what happened.

## Evidence of completion

Keep your work in a Git repository, **without passwords or keys**. Copy this checklist there, and let your mentor tick each item:

- [ ] Stage 1: a checked baseline, and a risk list
- [ ] Stage 2: central login, and a changing password
- [ ] Stage 3: an access test, and an access list
- [ ] Stage 4: a masked copy, and an audit log
- [ ] Stage 5: a monthly report, and a practiced leak
- [ ] Final project: presented, and the fault resolved

## Next steps

- Automate your checks with ideas from the [DBRE](postgresql-dbre.md) path
- Apply the same ideas in the cloud: stage 2 of the database engineer paths for [AWS](aws-database-engineer.md), [Google Cloud](gcp-database-engineer.md), and [Alibaba Cloud](alibaba-cloud-database-engineer.md)
