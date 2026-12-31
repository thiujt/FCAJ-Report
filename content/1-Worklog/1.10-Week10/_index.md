---
title: "Week 10 Worklog"
date: 2026-12-24
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

**Theme:** Project: deploying to Sydney, finding and fixing the Heartbeat alarm bug  
**Period:** 13/12/2026 – 19/12/2026

### Week 10 goals

* Get the stack onto AWS, watch the first runs and test failure cases on a QA stack.
* Fix the Heartbeat alarm bug the tests exposed and re-verify on AWS.

I worked on the project online this week; no office day.

### Tasks this week

| Day | Task | Start date | Completion date | Reference |
| --- | --- | --- | --- | --- |
| Mon | - Followed the first deployment: stack `CREATE_COMPLETE`, the 21:05 and 22:05 runs wrote all 34 locations, 3,060 backfill partitions | 14/12/2026 | 14/12/2026 | [sam deploy](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/sam-cli-command-reference-sam-deploy.html), [COST.md](https://github.com/thiujt/AWS-Project/blob/main/air-quality-pipeline/docs/COST.md) |
| Tue | - Followed the QA stack test results (T03, T13, T18, T20 pass) <br> - T11 failed: schedule stopped at 10:49, Heartbeat only fired at 14:50. Started looking for the cause | 15/12/2026 | 15/12/2026 | [CloudWatch alarm evaluation](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/alarm-evaluation.html) |
| Wed | - Found the cause: with missing data, CloudWatch falls back to older "good" datapoints <br> - Rewrote the rule with `FILL(age, 181)` over 9 × 15-minute periods <br> - Fixed Back/Forward and scrolling; cut the HTML/CSS/JS cache to 60 seconds <br> - Created the `integration/phase-7` branch | 16/12/2026 | 16/12/2026 | [CloudWatch metric math](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/using-metric-math.html) |
| Thu–Fri | - Reviewed the T11 retest on the QA stack and the production rollout (23:13 on 17 Dec) | 17/12/2026 | 18/12/2026 | [CloudWatch alarms](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html), [PHASE-6-7-CHECKLIST.md](https://github.com/thiujt/AWS-Project/blob/main/air-quality-pipeline/docs/PHASE-6-7-CHECKLIST.md) |

### Achievements

* Stack `aqi-pipeline` live in Sydney, public dashboard on CloudFront; backfill complete with 3,060 partitions.
* Test T11 exposed a Heartbeat alarm firing about 4 hours late; after the fix T11 passes (2 h 15 min 17 s).
* The new rule has run in production since 17 Dec.
