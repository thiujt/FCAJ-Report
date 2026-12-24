---
title: "Week 6 Worklog"
date: 2026-12-24
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Week 6 goals (18/11/2026 – 24/11/2026)

* Trigger Lambda from events and on a schedule.
* Observe an application and get alerted when it breaks.

### Tasks this week

| Day | Task | Start date | Completion date | Reference |
| --- | --- | --- | --- | --- |
| Wed | - **Practice:** an API Gateway HTTP API in front of Lambda | 18/11/2026 | 18/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| Thu–Fri | - EventBridge rules and EventBridge Scheduler (cron, time zones) <br> - **Practice:** an hourly Lambda | 19/11/2026 | 20/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| Mon–Tue | - CloudWatch Logs, Logs Insights, metrics, Embedded Metric Format <br> - **Practice:** an alarm emailing through SNS, tested with `set-alarm-state` <br> - CloudTrail | 23/11/2026 | 24/11/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Achievements

* A Lambda running hourly with EventBridge Scheduler in the Vietnam time zone.
* Created CloudWatch metrics, alarms and a dashboard; email through SNS.
* Learned Embedded Metric Format, emitting metrics without API calls.
