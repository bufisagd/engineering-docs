---
description: Create budget alerts for a Google Cloud project with gcloud, and understand what a budget does and does not do.
owner: Claude
status: draft
level: beginner
topics: [gcp, monitoring]
last_reviewed:
---

# Set a budget alert

Before you build anything that costs money, set a budget. In this tutorial you create a budget for each of your projects, with alerts at several levels, and learn what a budget can and can't do.

> **Status: draft.** Based on the Google Cloud documentation, checked in December 2026. The steps have not yet been run end to end.

## What you will have at the end

- A budget for the dev project and one for the prod project, each with three alert levels
- The knowledge that a budget **warns** but does **not stop** spending

Allow about 15 minutes.

## Prerequisites

- [Create projects](create-projects.md) and [Turn on APIs](turn-on-apis.md), so the Cloud Billing Budget API is on in the dev project
- The Billing Account Administrator or Billing Account Costs Manager role. On a personal trial account, you have it.

Budgets are free.

## Step 1: Know what a budget does

| A budget does | A budget does not |
|---|---|
| Compare actual and forecast spending with an amount you choose | Stop or limit any resource |
| Email billing administrators when a level is crossed | Act in real time. Cost data can arrive hours late. |
| Send a message to Pub/Sub, so a program can react | Cover other billing accounts |

So you also need the other habits from these tutorials: delete what you don't use, and check the bill yourself.

## Step 2: Find your billing account

```bash
gcloud billing accounts list
export BILLING_ACCOUNT=0X0X0X-0X0X0X-0X0X0X
export DEV_PROJECT=jdoe-learn-dev-4821
export PROD_PROJECT=jdoe-learn-prod-4821
```

Note the currency of the account in the console under **Billing > Account management**. A budget must use the same currency.

## Step 3: Create a budget for the dev project

This budget is US$20 a month, with alerts at 50% and 90% of actual spending, and at 100% of **forecast** spending:

```bash
gcloud billing budgets create \
  --billing-account=$BILLING_ACCOUNT \
  --display-name="learn-dev monthly" \
  --budget-amount=20USD \
  --filter-projects=projects/$DEV_PROJECT \
  --threshold-rule=percent=0.5 \
  --threshold-rule=percent=0.9 \
  --threshold-rule=percent=1.0,basis=forecasted-spend
```

| Option | Meaning |
|---|---|
| `--budget-amount` | The amount for each month, in the account's currency |
| `--filter-projects` | Count only this project. Without it, the budget covers the whole billing account. |
| `--threshold-rule=percent=0.5` | Alert when actual spending reaches 50% |
| `basis=forecasted-spend` | Alert when Google **predicts** you will reach that level by the end of the month. This warns you earlier. |

If `gcloud` says the API is not on, run `gcloud services enable billingbudgets.googleapis.com` in the active project and try again.

## Step 4: Create a budget for the prod project

Repeat with a different name, amount, and project:

```bash
gcloud billing budgets create \
  --billing-account=$BILLING_ACCOUNT \
  --display-name="learn-prod monthly" \
  --budget-amount=20USD \
  --filter-projects=projects/$PROD_PROJECT \
  --threshold-rule=percent=0.5 \
  --threshold-rule=percent=0.9 \
  --threshold-rule=percent=1.0,basis=forecasted-spend
```

## Step 5: Check your budgets

```bash
gcloud billing budgets list --billing-account=$BILLING_ACCOUNT \
  --format="table(displayName, amount.specifiedAmount.units, budgetFilter.projects)"
```

Then open **Billing > Budgets & alerts** in the console. You see each budget, the amount spent so far this month, and the forecast.

## Step 6: Decide who gets the alerts

By default, alerts go by email to the billing account's administrators and users. To send them to a team instead, open a budget in the console, and under **Manage notifications** link a Cloud Monitoring notification channel, such as a team email address.

For a program that reacts to alerts, for example to tell a chat channel, connect the budget to a Pub/Sub topic. See [programmatic notifications](https://docs.cloud.google.com/billing/docs/how-to/budgets-programmatic-notifications).

## What you learned

- A budget compares spending with an amount and sends alerts. It never stops spending.
- Forecast alerts warn you earlier than alerts on actual spending.
- Filter a budget by project, or it covers the whole billing account.
- Cost data can be hours late, so a budget is a safety net, not a brake.

## Exercise

Add a budget for the whole billing account, with no project filter, set to the most you could afford to lose in a month by mistake. Then explain what you would do in the first hour after it alerts.

## Next steps

- Next tutorial: [Track costs with labels](track-costs-with-labels.md)
- All tutorials for this stage: [Stage 1: Projects and cost](README.md#stage-1-projects-and-cost)
- Learning path: [Google Cloud foundations](../../../../learning-paths/gcp-foundations.md#stage-1-projects-and-cost), stage 1

## Sources

- [Create, edit, or delete budgets and budget alerts](https://docs.cloud.google.com/billing/docs/how-to/budgets)
- [`gcloud billing budgets create`](https://docs.cloud.google.com/sdk/gcloud/reference/billing/budgets/create)
- [Programmatic budget notifications](https://docs.cloud.google.com/billing/docs/how-to/budgets-programmatic-notifications)
