---
title: "Week 8 Worklog"
date: 2026-12-24
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Week 8 goals (10/12/2026 – 16/12/2026)

* Get the stack onto AWS and watch the first runs.
* Fix what the live run reveals.

### Tasks this week

| Day | Task | Start date | Completion date | Reference |
| --- | --- | --- | --- | --- |
| Mon | - Followed the first deployment: stack `CREATE_COMPLETE`, first two scheduled runs wrote all 34 locations, 3,060 backfill partitions | 14/12/2026 | 14/12/2026 |  |
| Tue–Wed | - Analysed the failed T11 case: the Heartbeat alarm fired after about 4 hours instead of 2 <br> - Found the cause (CloudWatch falls back to older datapoints) and rewrote the rule with `FILL(age, 181)` over 9 × 15-minute periods <br> - Fixed Back/Forward, scrolling, 60-second cache <br> - Created the `integration/phase-7` branch | 15/12/2026 | 16/12/2026 | [CloudWatch alarm evaluation](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/alarm-evaluation.html) |

### Achievements

* Stack `aqi-pipeline` live in Sydney, public dashboard on CloudFront.
* Found why the Heartbeat alarm was 4 hours late and rewrote the rule.
* Fixed Back/Forward and scrolling; cut the HTML/CSS/JS cache to 60 seconds.
