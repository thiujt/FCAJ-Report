---
title: "Week 10 Worklog"
date: 2026-12-24
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Week 10 goals

* Fix what the live run revealed and re-verify on AWS.
* Complete the 7-day continuous run and finalise the diagram.

I worked on the project online this week; no office day.

### Tasks this week

| Day | Task | Start date | Completion date | Reference |
| --- | --- | --- | --- | --- |
| Wed | - Found the cause: with missing data, CloudWatch falls back to older "good" datapoints <br> - Rewrote the rule with `FILL(age, 181)` over 9 × 15-minute periods <br> - Fixed Back/Forward and scrolling; cut the HTML/CSS/JS cache to 60 seconds <br> - Created the `integration/phase-7` branch | 16/12/2026 | 16/12/2026 | [CloudWatch metric math](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/using-metric-math.html) |
| Thu–Fri | - Reviewed the T11 retest on the QA stack and the production rollout (23:13 on 17 Dec) | 17/12/2026 | 18/12/2026 | [CloudWatch alarms](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html), [PHASE-6-7-CHECKLIST.md](https://github.com/thiujt/AWS-Project/blob/main/air-quality-pipeline/docs/PHASE-6-7-CHECKLIST.md) |
| Mon | - Checked the 7-day milestone: site still updating all 34 locations <br> - Found the UI fix was not in production yet; merged the team's commits <br> - Redrew the architecture diagram | 21/12/2026 | 21/12/2026 | <https://aws.amazon.com/architecture/icons/> |

### Achievements

* T11 passes after the fix (2 h 15 min 17 s); the new rule runs in production.
* The 7-day run completed without errors.
* Redrew the 34-location architecture diagram with draw.io and AWS Architecture Icons.
