---
title: "Week 6 Worklog"
date: 2026-12-24
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

**Theme:** Events and scheduling: API Gateway, EventBridge, CloudWatch, SNS  
**Period:** 15/11/2026 – 21/11/2026

### Week 6 goals

* Trigger Lambda from events and on a schedule.
* Observe an application and get alerted when it breaks.

Online self-study this week; no office day.

### Tasks this week

| Day | Task | Start date | Completion date | Reference |
| --- | --- | --- | --- | --- |
| Mon | - **Practice:** an API Gateway HTTP API in front of Lambda | 16/11/2026 | 16/11/2026 | [API Gateway HTTP APIs](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api.html) |
| Tue–Wed | - EventBridge rules and EventBridge Scheduler (cron, time zones) <br> - **Practice:** an hourly Lambda | 17/11/2026 | 18/11/2026 | [EventBridge Scheduler](https://docs.aws.amazon.com/scheduler/latest/UserGuide/schedule-types.html) |
| Thu–Fri | - CloudWatch Logs, Logs Insights, metrics, Embedded Metric Format <br> - **Practice:** an alarm emailing through SNS, tested with `set-alarm-state` <br> - CloudTrail | 19/11/2026 | 20/11/2026 | [Embedded Metric Format](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch_Embedded_Metric_Format.html) |

### Achievements

* A Lambda running hourly with EventBridge Scheduler in the Vietnam time zone.
* Created CloudWatch metrics, alarms and a dashboard; email through SNS.
* Learned Embedded Metric Format, emitting metrics without API calls.
