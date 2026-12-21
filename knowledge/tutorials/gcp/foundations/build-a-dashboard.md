---
description: Install the Ops Agent on a Compute Engine VM, build a Cloud Monitoring dashboard for CPU, disk, and network, and create a metric from logs.
owner: Claude
status: draft
level: intermediate
topics: [gcp, monitoring]
last_reviewed:
---

# Build a dashboard

Logs tell you what happened. **Metrics** show how things change over time: CPU, disk, traffic. In this tutorial you collect more metrics from the VM, put them on a dashboard, and turn a log into a metric.

> **Status: draft.** Based on the Google Cloud documentation, checked in December 2026. The steps have not yet been run end to end.

## What you will have at the end

- The Ops Agent on `file-vm`, sending memory, disk, and system logs
- A dashboard, `file-vm`, with CPU, disk use, and network charts
- A logs-based metric, `iam_policy_changes`, that counts IAM policy changes

Allow about 35 minutes.

## Prerequisites

- [Route logs to a bucket](route-logs-to-a-bucket.md)

Metrics from Google Cloud services are free. Ops Agent metrics are charged per MiB ingested above a free allotment; one VM stays within it. Dashboards are free.

## Step 1: Look at the built-in metrics

Compute Engine sends some metrics without an agent, such as CPU utilization and network bytes. It can't see inside the operating system, so there is no memory or disk-use metric without an agent.

In the console, open **Monitoring > Metrics explorer**, choose **VM Instance > Instance > CPU utilization**, and filter to `file-vm`.

## Step 2: Let the VM write metrics and logs

The Ops Agent writes as the VM's service account, `file-writer`. Grant it the two roles it needs:

```bash
gcloud config configurations activate learn-dev
export DEV_PROJECT=$(gcloud config get-value project)
export SA=file-writer@$DEV_PROJECT.iam.gserviceaccount.com

for role in roles/monitoring.metricWriter roles/logging.logWriter; do
  gcloud projects add-iam-policy-binding $DEV_PROJECT --member=serviceAccount:$SA --role=$role
done
```

These roles only allow writing metrics and logs, not reading them.

## Step 3: Install the Ops Agent

```bash
gcloud compute ssh file-vm --zone=europe-west1-b --tunnel-through-iap
curl -sSO https://dl.google.com/cloudagents/add-google-cloud-ops-agent-repo.sh
sudo bash add-google-cloud-ops-agent-repo.sh --also-install
sudo systemctl status google-cloud-ops-agent"*" --no-pager | head -20
exit
```

The download works because of Cloud NAT from stage 3. After a few minutes, the Metrics explorer has **VM Instance > Memory > Memory utilization** and **Disk > Disk utilization** for `file-vm`, and the system logs show up in Logging. Run the syslog query from [Search logs](search-logs.md) again: you now see the cron runs.

## Step 4: Create the dashboard

Get the VM's ID, which the charts filter on:

```bash
VM_ID=$(gcloud compute instances describe file-vm --zone=europe-west1-b --format="value(id)")
```

Write the dashboard as JSON:

```bash
cat > dashboard.json <<JSON
{
  "displayName": "file-vm",
  "gridLayout": {
    "columns": "2",
    "widgets": [
      {
        "title": "CPU utilization",
        "xyChart": {"dataSets": [{"plotType": "LINE", "timeSeriesQuery": {"timeSeriesFilter": {
          "filter": "metric.type=\"compute.googleapis.com/instance/cpu/utilization\" resource.type=\"gce_instance\" resource.label.\"instance_id\"=\"$VM_ID\"",
          "aggregation": {"alignmentPeriod": "60s", "perSeriesAligner": "ALIGN_MEAN"}}}}]}
      },
      {
        "title": "Disk used (%)",
        "xyChart": {"dataSets": [{"plotType": "LINE", "timeSeriesQuery": {"timeSeriesFilter": {
          "filter": "metric.type=\"agent.googleapis.com/disk/percent_used\" metric.label.\"state\"=\"used\" resource.type=\"gce_instance\" resource.label.\"instance_id\"=\"$VM_ID\"",
          "aggregation": {"alignmentPeriod": "60s", "perSeriesAligner": "ALIGN_MEAN"}}}}]}
      },
      {
        "title": "Network received (bytes/s)",
        "xyChart": {"dataSets": [{"plotType": "LINE", "timeSeriesQuery": {"timeSeriesFilter": {
          "filter": "metric.type=\"compute.googleapis.com/instance/network/received_bytes_count\" resource.type=\"gce_instance\" resource.label.\"instance_id\"=\"$VM_ID\"",
          "aggregation": {"alignmentPeriod": "60s", "perSeriesAligner": "ALIGN_RATE"}}}}]}
      },
      {
        "title": "Network sent (bytes/s)",
        "xyChart": {"dataSets": [{"plotType": "LINE", "timeSeriesQuery": {"timeSeriesFilter": {
          "filter": "metric.type=\"compute.googleapis.com/instance/network/sent_bytes_count\" resource.type=\"gce_instance\" resource.label.\"instance_id\"=\"$VM_ID\"",
          "aggregation": {"alignmentPeriod": "60s", "perSeriesAligner": "ALIGN_RATE"}}}}]}
      }
    ]
  }
}
JSON

gcloud monitoring dashboards create --config-from-file=dashboard.json
```

- `ALIGN_MEAN` averages a gauge, such as CPU, over each minute.
- `ALIGN_RATE` turns a counter, such as total bytes, into bytes per second.

Open **Monitoring > Dashboards > file-vm** to see it. Building a chart in the console first, then copying its JSON, is a good way to write the next one.

## Step 5: Create a metric from logs

A **logs-based metric** counts matching log entries, so you can chart or alert on them. Count IAM policy changes:

```bash
gcloud logging metrics create iam_policy_changes \
  --description="Number of IAM policy changes" \
  --log-filter='logName:"cloudaudit.googleapis.com%2Factivity" AND protoPayload.methodName:"SetIamPolicy"'
```

Make a change, so there is something to count:

```bash
gcloud projects add-iam-policy-binding $DEV_PROJECT \
  --member=user:tester@gmail.com --role=roles/viewer
gcloud projects remove-iam-policy-binding $DEV_PROJECT \
  --member=user:tester@gmail.com --role=roles/viewer
```

The metric appears in the Metrics explorer as `logging/user/iam_policy_changes` after a few minutes. It only counts entries from after it was created.

## What you learned

- Built-in VM metrics can't see memory or disk use. The Ops Agent adds them, and the system logs.
- A dashboard is a JSON document of charts; each chart is a metric filter and an aggregation.
- A logs-based metric turns log entries into numbers you can chart and alert on.

## Exercise

Add a fifth chart to the dashboard for memory utilization (`agent.googleapis.com/memory/percent_used`, state `used`). Update the dashboard with `gcloud monitoring dashboards update`; you need the dashboard's ID and its current `etag` from `gcloud monitoring dashboards list`.

## Next steps

- Next tutorial: [Create an alert](create-an-alert.md)
- All tutorials for this stage: [Stage 5: Logging and monitoring](README.md#stage-5-logging-and-monitoring)
- Learning path: [Google Cloud foundations](../../../../learning-paths/gcp-foundations.md#stage-5-logging-and-monitoring), stage 5

## Sources

- [Install the Ops Agent](https://docs.cloud.google.com/monitoring/agent/ops-agent/installation)
- [Create and manage dashboards by API](https://docs.cloud.google.com/monitoring/dashboards/api-dashboard)
- [Compute Engine metrics](https://docs.cloud.google.com/monitoring/api/metrics_gcp_c)
- [Ops Agent metrics](https://docs.cloud.google.com/monitoring/api/metrics_opsagent)
- [Logs-based metrics](https://docs.cloud.google.com/logging/docs/logs-based-metrics)
