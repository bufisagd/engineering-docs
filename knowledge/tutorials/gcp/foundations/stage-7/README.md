# Google Cloud foundations, stage 7: Infrastructure as code

These tutorials teach the topics of [stage 7 of the Google Cloud foundations learning path](../../../../../learning-paths/gcp-foundations.md#stage-7-infrastructure-as-code), one topic at a time. Do them in order: each one adds to the same Terraform folder, `~/learn-terraform`.

## Before you start

- The [stage 3 tutorials](../stage-3/README.md), with the network `learn-vpc`, which tutorial 4 imports
- Git installed, and basic Git knowledge, for the last tutorial

## Tutorials

| Order | Tutorial | Topic in the path | Time | You will |
|---|---|---|---|---|
| 1 | [Write your first Terraform](write-your-first-terraform.md) | Terraform, Provider | 30 min | Install Terraform, and create, change, and destroy a bucket from code |
| 2 | [Store Terraform state in a bucket](store-terraform-state-in-a-bucket.md) | State | 20 min | Move the state to Cloud Storage, with locking and versions |
| 3 | [Use modules and variables](use-modules-and-variables.md) | Terraform | 35 min | Write a network module, and use it with variables and outputs |
| 4 | [Import existing resources](import-existing-resources.md) | Terraform | 30 min | Bring a network made by hand under Terraform, and detect drift |
| 5 | [Run Terraform in Cloud Build](run-terraform-in-cloud-build.md) | Pipelines, Foundations at scale, Design review | 35 min | Run `plan` in a pipeline as a service account, and learn the review flow |

## When you finish

- Keep the state bucket. Destroy the resources the tutorials created, as tutorial 5 explains; `learn-vpc` stays, because tutorial 4 hands it back.
- Do the stage's practice task in the learning path, and show the result to your mentor.
- You have finished the foundations path. Continue with the [database engineer](../../database-engineer/stage-1/README.md) or [data engineer](../../data-engineer/stage-1/README.md) tutorials.

## Related

- [All Google Cloud tutorials](../../README.md)
