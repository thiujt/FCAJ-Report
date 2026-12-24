---
title: "Week 5 Worklog"
date: 2026-12-24
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Week 5 goals (11/11/2026 – 17/11/2026)

* Choose a database type for a given problem.
* Write and run Lambda functions.

### Tasks this week

| Day | Task | Start date | Completion date | Reference |
| --- | --- | --- | --- | --- |
| Wed–Thu | - RDS: Multi-AZ, read replicas, backups <br> - **Practice:** RDS MySQL in a private subnet, connected from EC2 | 11/11/2026 | 12/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| Fri | - **Practice:** DynamoDB (partition key, sort key, on-demand) | 13/11/2026 | 13/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| Mon–Tue | - Lambda: runtimes, handlers, timeout, memory, execution role <br> - **Practice:** a Node.js 22 Lambda writing to S3 | 16/11/2026 | 17/11/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Achievements

* Created RDS MySQL in a private subnet and an on-demand DynamoDB table.
* A Node.js Lambda reading/writing S3 through an IAM role, no access keys.
* Realised that for append-only analytics data, S3 + Athena is cheaper than RDS.
