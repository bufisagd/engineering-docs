# Google Cloud foundations, stage 5: Logging and monitoring

These tutorials teach the topics of [stage 5 of the Google Cloud foundations learning path](../../../../../learning-paths/gcp-foundations.md#stage-5-logging-and-monitoring), one topic at a time. Do them in order: each one uses what the one before it created.

## Before you start

- The [stage 4 tutorials](../stage-4/README.md), with the VM `file-vm` running and the Cloud Run job `file-job`
- An email address that can receive alerts

## Tutorials

| Order | Tutorial | Topic in the path | Time | You will |
|---|---|---|---|---|
| 1 | [Search logs](search-logs.md) | Logs | 25 min | Find and filter log entries with the logging query language |
| 2 | [Find who changed what](find-who-changed-what.md) | Audit logs | 25 min | Read admin activity logs, and turn on data access logs for Cloud Storage |
| 3 | [Route logs to a bucket](route-logs-to-a-bucket.md) | Log routing | 25 min | Keep audit logs for a year in a log bucket of your own |
| 4 | [Build a dashboard](build-a-dashboard.md) | Metrics | 35 min | Install the Ops Agent, build a VM dashboard, and create a metric from logs |
| 5 | [Create an alert](create-an-alert.md) | Alerts | 30 min | Get an email when CPU stays above 80%, and trigger it |
| 6 | [Set up an uptime check](set-up-an-uptime-check.md) | Uptime | 25 min | Check from outside Google Cloud that a web service answers |

## When you finish

- Keep the VM, the dashboard, the alert policy, the log bucket, and the sink. Stage 7 rebuilds some of them with Terraform.
- Turn off the data access logs for Cloud Storage if you no longer need them, as tutorial 2 explains.
- Do the stage's practice task in the learning path, and show the result to your mentor.

## Related

- [All Google Cloud tutorials](../../README.md)
