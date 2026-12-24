---
title: "Week 4 Worklog"
date: 2026-12-24
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Week 4 goals (12/11/2026 – 18/11/2026)

* Write and run Lambda functions.
* Trigger Lambda from events and on a schedule.

### Tasks this week

| Day | Task | Start date | Completion date | Reference |
| --- | --- | --- | --- | --- |
| Thu–Fri | - Lambda: runtimes, handlers, timeout, memory, execution role <br> - **Practice:** a Node.js 22 Lambda writing to S3 | 12/11/2026 | 13/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| Mon | - **Practice:** an API Gateway HTTP API in front of Lambda | 16/11/2026 | 16/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| Tue–Wed | - EventBridge rules and EventBridge Scheduler (cron, time zones) <br> - **Practice:** an hourly Lambda, logs in CloudWatch | 17/11/2026 | 18/11/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Achievements

* A Node.js Lambda reading/writing S3 through an IAM role, no access keys.
* A Lambda running hourly with EventBridge Scheduler in the Vietnam time zone.
* Understood per-invocation pricing; Arm64 is cheaper.
