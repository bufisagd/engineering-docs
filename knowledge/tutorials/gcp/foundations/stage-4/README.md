# Google Cloud foundations, stage 4: Compute and storage basics

These tutorials teach the topics of [stage 4 of the Google Cloud foundations learning path](../../../../../learning-paths/gcp-foundations.md#stage-4-compute-and-storage-basics), one topic at a time. Do them in order: each one uses what the one before it created.

## Before you start

- The [stage 3 tutorials](../stage-3/README.md), with the network `learn-vpc`, its firewall rules, and Cloud NAT
- The service account `file-writer` and the buckets `-uploads` and `-private` from [stage 2](../stage-2/README.md)

## Tutorials

| Order | Tutorial | Topic in the path | Time | You will |
|---|---|---|---|---|
| 1 | [Create a VM](create-a-vm.md) | VMs | 30 min | Create a private VM that runs as a service account, and writes a file to a bucket every hour |
| 2 | [Store files in Cloud Storage](store-files-in-cloud-storage.md) | Object storage | 25 min | Choose storage classes, and delete old files with a lifecycle rule |
| 3 | [Control bucket access](control-bucket-access.md) | Bucket access | 20 min | Use uniform access and public access prevention, so a bucket can't leak |
| 4 | [Run a scheduled job on Cloud Run](run-a-scheduled-job-on-cloud-run.md) | Small jobs, Containers | 35 min | Run the same task as a container on a schedule, and compare its cost with the VM |

## When you finish

- Keep the VM `file-vm`, the buckets, and the Cloud Run job `file-job`. Stages 5 and 6 use them.
- Stop the VM when you are not working on it: `gcloud compute instances stop file-vm --zone=europe-west1-b`.
- Do the stage's practice task in the learning path, and show the result to your mentor.

## Related

- [All Google Cloud tutorials](../../README.md)
