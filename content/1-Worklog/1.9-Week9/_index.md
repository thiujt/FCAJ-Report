---
title: "Week 9 Worklog"
date: 2026-12-24
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Week 9 goals

* Get the stack onto AWS and watch the first runs.
* Test failure cases on a QA stack.

I worked on the project online this week; no office day.

### Tasks this week

| Day | Task | Start date | Completion date | Reference |
| --- | --- | --- | --- | --- |
| Mon | - Followed the first deployment: stack `CREATE_COMPLETE`, the 21:05 and 22:05 runs wrote all 34 locations, 3,060 backfill partitions | 14/12/2026 | 14/12/2026 | [sam deploy](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/sam-cli-command-reference-sam-deploy.html), [COST.md](https://github.com/thiujt/AWS-Project/blob/main/air-quality-pipeline/docs/COST.md) |
| Tue | - Followed the QA stack test results (T03, T13, T18, T20 pass) <br> - T11 failed: schedule stopped at 10:49, Heartbeat only fired at 14:50. Started looking for the cause | 15/12/2026 | 15/12/2026 | [CloudWatch alarm evaluation](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/alarm-evaluation.html) |

### Achievements

* Stack `aqi-pipeline` live in Sydney, public dashboard on CloudFront.
* Backfill complete: 3,060 partitions.
* Test T11 exposed a bug: the Heartbeat alarm fired about 4 hours late.
