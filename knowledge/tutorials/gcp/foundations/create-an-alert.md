---
description: Create a Cloud Monitoring alert policy that emails you when a VM's CPU stays above 80% for five minutes, and trigger it with a stress test.
owner: Claude
status: draft
level: intermediate
topics: [gcp, monitoring]
last_reviewed:
---

# Create an alert

A dashboard only helps when someone looks at it. An **alert policy** watches a metric for you and sends a notification when something is wrong. In this tutorial you get an email when the VM's CPU stays high, and then you make it happen.

> **Status: draft.** Based on the Google Cloud documentation, checked in December 2026. The steps have not yet been run end to end.

## What you will have at the end

- An email notification channel
- An alert policy, `file-vm CPU above 80%`, that opens an incident after five minutes
- An incident that you triggered, received, and saw close

Allow about 30 minutes.

## Prerequisites

- [Build a dashboard](build-a-dashboard.md)

Alert policies on Google Cloud metrics are charged per condition and per time series checked. One policy on one VM costs a few cents a month.

## Step 1: Learn the parts of an alert policy

- A **condition**: a metric, a filter, a threshold, and how long it must hold
- **Notification channels**: where to send it, such as email, SMS, Slack, or Pub/Sub
- **Documentation**: what the person who gets the alert should do

When the condition is true for long enough, Monitoring opens an **incident** and notifies the channels. When it is false again, the incident closes.

## Step 2: Create an email channel

```bash
gcloud config configurations activate learn-dev

gcloud beta monitoring channels create \
  --display-name="My email" \
  --type=email \
  --channel-labels=email_address=you@example.com

CHANNEL=$(gcloud beta monitoring channels list \
  --filter='displayName="My email"' --format="value(name)")
echo $CHANNEL
```

Replace `you@example.com` with your own address. The channel name looks like `projects/PROJECT_ID/notificationChannels/1234567890`.

## Step 3: Write the policy

```bash
VM_ID=$(gcloud compute instances describe file-vm --zone=europe-west1-b --format="value(id)")

cat > cpu-policy.json <<JSON
{
  "displayName": "file-vm CPU above 80%",
  "combiner": "OR",
  "conditions": [
    {
      "displayName": "CPU above 80% for 5 minutes",
      "conditionThreshold": {
        "filter": "metric.type=\"compute.googleapis.com/instance/cpu/utilization\" AND resource.type=\"gce_instance\" AND resource.labels.instance_id=\"$VM_ID\"",
        "aggregations": [{"alignmentPeriod": "60s", "perSeriesAligner": "ALIGN_MEAN"}],
        "comparison": "COMPARISON_GT",
        "thresholdValue": 0.8,
        "duration": "300s",
        "trigger": {"count": 1}
      }
    }
  ],
  "notificationChannels": ["$CHANNEL"],
  "documentation": {
    "content": "CPU on file-vm has been above 80% for 5 minutes. Log in with IAP and check the top processes with top.",
    "mimeType": "text/markdown"
  }
}
JSON

gcloud monitoring policies create --policy-from-file=cpu-policy.json
```

- CPU utilization is a fraction: `0.8` means 80%.
- `"duration": "300s"` means the value must stay above the threshold for five minutes. A short spike doesn't alert.

## Step 4: Trigger it

Install a load tool on the VM and keep both CPUs busy for ten minutes:

```bash
gcloud compute ssh file-vm --zone=europe-west1-b --tunnel-through-iap
sudo apt-get install -y stress-ng
stress-ng --cpu 2 --timeout 600s
exit
```

Watch the CPU chart on your dashboard climb. About five to seven minutes after it passes 80%, you get an email, and **Monitoring > Alerting** shows an open incident. When `stress-ng` stops, the incident closes and you get a second email.

An `e2-small` has shared CPUs and can burst. If CPU doesn't reach 80%, run `stress-ng` with `--cpu 4`.

## Step 5: Review the incident

In **Monitoring > Alerting**, open the incident. You see the chart, the time it opened and closed, and your documentation text. In real work, **acknowledge** an incident when you start working on it, so others know.

## What you learned

- An alert policy is a condition, notification channels, and documentation.
- A duration stops short spikes from waking people up.
- Test every alert by triggering it, so you know it reaches you.

## Exercise

Create a second policy on the logs-based metric `iam_policy_changes` from the last tutorial, that emails you when its count is above 0. Build it in the console, then look at its JSON with `gcloud monitoring policies list --format=json`.

## Next steps

- Next tutorial: [Set up an uptime check](set-up-an-uptime-check.md)
- All tutorials for this stage: [Stage 5: Logging and monitoring](README.md#stage-5-logging-and-monitoring)
- Learning path: [Google Cloud foundations](../../../../learning-paths/gcp-foundations.md#stage-5-logging-and-monitoring), stage 5

## Sources

- [Alerting overview](https://docs.cloud.google.com/monitoring/alerts)
- [Create alerting policies by using the API](https://docs.cloud.google.com/monitoring/alerts/using-alerting-api)
- [Create and manage notification channels](https://docs.cloud.google.com/monitoring/support/notification-options)
- [Cloud Monitoring pricing](https://cloud.google.com/stackdriver/pricing)
