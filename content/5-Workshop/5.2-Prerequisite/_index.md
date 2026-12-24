---
title : "Prerequisites"
date : 2026-12-24
weight : 2
chapter : false
pre : " <b> 5.2. </b> "
---

#### Tools

| Tool | Version used | Check |
|---|---|---|
| Git | 2.x | `git --version` |
| Node.js | 22.16.0 | `node --version` |
| AWS CLI | v2 | `aws --version` |
| AWS SAM CLI | 1.x | `sam --version` |

On Windows, every command in this workshop runs in Git Bash.

#### Account and Region

The team shared one AWS account (a teammate's) in **Asia Pacific (Sydney) `ap-southeast-2`**, with a CLI profile named `fcaj-workshop` using short-lived credentials (`aws login`). Confirm the account before doing anything:

```bash
aws sts get-caller-identity --profile fcaj-workshop --region ap-southeast-2
```

![AWS identity check](/images/5-Workshop/5.2-Prerequisite/sts-identity.png)

{{% notice warning %}}
Never put access keys, `.env` or `samconfig.toml` into git or screenshots. Mask the Account ID before adding a screenshot to a report.
{{% /notice %}}

#### Required IAM permissions

Whoever runs `sam deploy` needs permission to create the template's resources through CloudFormation:

| Permission group | Used for |
|---|---|
| CloudFormation (create, describe, execute change sets) and the SAM transform | `sam deploy`, deleting the stack |
| S3 | The SAM artifact bucket and the data and web buckets |
| IAM: create roles, `iam:PassRole` for Lambda and Scheduler | The template creates 2 roles; deploying requires acknowledging `CAPABILITY_IAM` |
| Lambda, EventBridge Scheduler, Glue, Athena, CloudFront, CloudWatch, CloudWatch Logs, SNS | Creating the remaining resources |

These are the **deployer's** permissions. The system itself runs under two least-privilege roles created by the template (see Security on page 5.8). Reference: [Permissions for AWS SAM](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/sam-permissions-cloudformation.html).

#### Create a Budget before anything else

Budget `fcaj-workshop-monthly` caps spending at **USD 10/month** and emails at USD 5 and USD 10 actual cost.

![AWS Budget](/images/5-Workshop/5.2-Prerequisite/budget.png)

#### Check on the AWS Console

Region **Asia Pacific (Sydney)**. Screenshots from the team AWS account, Account ID masked.

1. **Billing and Cost Management → Budgets**: the USD 10/month budget, current spend and the USD 5 and USD 10 alert thresholds.

{{< console file="5.2-budget.png" alt="Billing and Cost Management → Budgets" >}}

#### Run everything locally first

```bash
git clone https://github.com/thiujt/AWS-Project.git
cd AWS-Project/air-quality-pipeline
npm test
```

The tests need neither network nor AWS. At the final integration commit **51/51 tests pass**.

![npm test](/images/5-Workshop/5.2-Prerequisite/npm-test.png)

To see the dashboard with live data before deploying:

```bash
node scripts/dev-server.mjs --live
```

Open `http://localhost:5173`. The server calls Open-Meteo and builds `dashboard.json` with the same code as the Lambda, which let me work on the UI without waiting for the AWS stack.

![Dashboard running locally](/images/5-Workshop/5.2-Prerequisite/local-dashboard.png)
