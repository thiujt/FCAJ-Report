---
title: "Week 10 Worklog"
date: 2026-12-24
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

**Theme:** Project: deploying to Sydney and fixing the Heartbeat alarm  
**Period:** 14/12/2026 – 20/12/2026

### Week 10 goals

* Put the stack on AWS and fix what the tests exposed.

### Tasks completed this week

| Day | Task | Start date | Completion date | Reference |
| --- | --- | --- | --- | --- |
| Wed | **Deployment:** after the first deployment (14 Dec) the stack ran all 34 locations, 3,060 backfill partitions. **Fix:** test T11 showed the Heartbeat alarm firing about 4 hours late; found the cause and rewrote the rule with `FILL(age, 181)`. | 16/12/2026 | 16/12/2026 | [CloudWatch metric math](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/using-metric-math.html) |

### Week 10 achievements

* Stack live in Sydney, public dashboard on CloudFront.
* T11 passes after the fix (2 h 15 min 17 s); the new rule has run in production since 17 Dec.
