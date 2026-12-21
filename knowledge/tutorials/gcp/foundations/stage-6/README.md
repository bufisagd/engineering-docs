# Google Cloud foundations, stage 6: Security basics

These tutorials teach the topics of [stage 6 of the Google Cloud foundations learning path](../../../../../learning-paths/gcp-foundations.md#stage-6-security-basics), one topic at a time. Do them in order: each one uses what the one before it created.

## Before you start

- The [stage 4 tutorials](../stage-4/README.md), with the Cloud Run job `file-job` and the service account `file-writer`
- The [stage 5 tutorials](../stage-5/README.md), for audit logs

Tutorials 3 and 4 have parts that need an **organization**, which personal Gmail accounts don't have. Those parts are marked; the rest works without one.

## Tutorials

| Order | Tutorial | Topic in the path | Time | You will |
|---|---|---|---|---|
| 1 | [Encrypt with your own key](encrypt-with-your-own-key.md) | Encryption | 30 min | Create a Cloud KMS key and use it as the default key of a bucket |
| 2 | [Store a secret](store-a-secret.md) | Secrets | 30 min | Keep a password in Secret Manager, and read it from the Cloud Run job |
| 3 | [Review security findings](review-security-findings.md) | Posture, Shared responsibility | 30 min | Check a project for common misconfigurations, and fix one |
| 4 | [Try VPC Service Controls](try-vpc-service-controls.md) | Perimeters | 25 min | Learn how a perimeter stops data from leaving, and test one in dry-run mode |

## When you finish

- Keep the secret `db-password` and the key ring. Stage 7 uses the secret. Key rings and keys can't be deleted, only their key versions.
- Do the stage's practice task in the learning path, and show the result to your mentor.

## Related

- [All Google Cloud tutorials](../../README.md)
