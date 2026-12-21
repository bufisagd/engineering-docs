# Google Cloud for database engineers, stage 2: Access and security

These tutorials teach the topics of [stage 2 of the Google Cloud for database engineers learning path](../../../../../learning-paths/gcp-database-engineer.md#stage-2-access-and-security), one topic at a time. Do them in order: each one uses what the one before it created.

## Before you start

- The [stage 1 tutorials](../stage-1/README.md), with the instance `learn-pg` and the roles in `appdb`
- The network from the foundations [stage 3 tutorials](../../foundations/stage-3/README.md): `learn-vpc`, Cloud NAT, the private services range and connection, and the DNS zone `learn-internal`

## Tutorials

| Order | Tutorial | Topic in the path | Time | You will |
|---|---|---|---|---|
| 1 | [Give Cloud SQL a private IP](give-cloud-sql-a-private-ip.md) | Connections, Private access | 35 min | Move the instance off the internet, and connect from a VM in the same network |
| 2 | [Connect with the Auth Proxy](connect-with-the-auth-proxy.md) | Auth Proxy | 25 min | Connect through the Cloud SQL Auth Proxy, authorized by IAM, with no IP allowlists |
| 3 | [Log in with IAM](log-in-with-iam.md) | Login | 25 min | Log in as a service account with no password |
| 4 | [Require encrypted connections](require-encrypted-connections.md) | Encryption | 25 min | Refuse unencrypted connections, and verify the server's certificate |
| 5 | [Audit with pgAudit](audit-with-pgaudit.md) | Audit | 30 min | Log every read and write on one table, and find your own query |

## When you finish

- Keep the instance and the VM `pg-client`. Stages 3 and 4 use them.
- Stop both when you are not working on them.
- Do the stage's practice task in the learning path, and show the result to your mentor.

## Related

- [All Google Cloud tutorials](../../README.md)
