---
title : "Deploy the infrastructure with AWS SAM"
date : 2026-12-24
weight : 3
chapter : false
pre : " <b> 5.3. </b> "
---

`template.yaml` declares every resource. One `sam deploy` creates 2 S3 buckets, the Lambda function and its IAM role, the schedule and its own role, a Glue database and table, an Athena workgroup, a CloudFront distribution with security headers, an SNS topic, 8 alarms and 1 CloudWatch dashboard.

#### Step 1 · Configure

```bash
cp samconfig.toml.example samconfig.toml
```

| Parameter | Default | Notes |
|---|---|---|
| `AlertEmail` | required | The team's shared address for all alarms |
| `AqiThreshold` | `150` | US AQI threshold for the "high AQI" alarms ("Unhealthy") |
| `ScheduleState` | `ENABLED` | Set to `DISABLED` to test the Heartbeat alarm |
| `GlueDatabaseName` | `aqi_db` | |
| `ProjectionStartDate` | `2025-01-01` | Earliest date Athena looks for partitions |

`samconfig.toml` is in `.gitignore` because it holds a real email address.

#### Step 2 · Validate and build

```bash
sam validate --lint
sam build
```

![sam validate and sam build](/images/5-Workshop/5.3-Deploy-stack/sam-build.png)

#### Step 3 · Deploy and read the change set

```bash
sam deploy
```

Read the change set before typing `y`. On the first deployment every line is `Add`. On later updates, watch the **Replacement** column: `True` means the resource is deleted and recreated, which for a bucket or a distribution can lose data or change the URL.

![Change set](/images/5-Workshop/5.3-Deploy-stack/changeset.png)

The first deployment takes about 5–15 minutes, mostly waiting for CloudFront. The team's stack reached `CREATE_COMPLETE` on 14 December 2026.

![Stack outputs](/images/5-Workshop/5.3-Deploy-stack/outputs.png)

Note the three outputs: `WebsiteUrl`, `IngestFunctionName`, `OpsDashboardUrl`.

![Stack in CloudFormation](/images/5-Workshop/5.3-Deploy-stack/cloudformation.png)

#### Step 4 · Confirm the SNS email

Open "AWS Notification - Subscription Confirmation" and click **Confirm subscription**. Without it, alarms still change state but nobody receives the email.

![SNS confirmation](/images/5-Workshop/5.3-Deploy-stack/sns-confirm.png)

{{% notice info %}}
**Deploy-turn rule.** The team had a single shared stack. Before running `sam deploy`, a member had to write their name under "current turn" in `PROJECT-STATUS.md` on the main branch. I set this rule on 4 December so that two people would not deploy two different templates over each other.
{{% /notice %}}
