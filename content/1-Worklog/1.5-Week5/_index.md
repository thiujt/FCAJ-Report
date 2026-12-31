---
title: "Week 5 Worklog"
date: 2026-12-24
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

**Theme:** Databases and serverless: RDS, DynamoDB, Lambda  
**Period:** 08/11/2026 – 14/11/2026

### Week 5 goals

* Choose a database type for a given problem.
* Write and run Lambda functions.

**Days at the FCAJ office:** 10 Nov (Tue).

### Tasks this week

| Day | Task | Start date | Completion date | Reference |
| --- | --- | --- | --- | --- |
| Mon | - RDS: Multi-AZ, read replicas, backups | 09/11/2026 | 09/11/2026 | [RDS Multi-AZ](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.html) |
| Tue · **Office** | - **Practice at the office:** RDS MySQL in a private subnet, connected from EC2 | 10/11/2026 | 10/11/2026 | [Connect to a DB instance](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_CommonTasks.Connect.html) |
| Wed | - **Practice:** DynamoDB (partition key, sort key, on-demand) | 11/11/2026 | 11/11/2026 | [DynamoDB core components](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.CoreComponents.html) |
| Thu–Fri | - Lambda: runtimes, handlers, timeout, memory, execution role <br> - **Practice:** a Node.js 22 Lambda writing to S3 | 12/11/2026 | 13/11/2026 | [Lambda with Node.js](https://docs.aws.amazon.com/lambda/latest/dg/lambda-nodejs.html) |

### Achievements

* Created RDS MySQL in a private subnet and an on-demand DynamoDB table.
* A Node.js Lambda reading/writing S3 through an IAM role, no access keys.
* Realised that for append-only analytics data, S3 + Athena is cheaper than RDS.
