---
title: "Week 5 Worklog"
date: 2026-12-24
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

**Theme:** Databases and serverless: RDS, DynamoDB, Lambda  
**Period:** 09/11/2026 – 15/11/2026

### Week 5 goals

* Choose a database type and write Lambda functions.

### Tasks completed this week

| Day | Task | Start date | Completion date | Reference |
| --- | --- | --- | --- | --- |
| Tue | **Databases:** compared RDS and DynamoDB, created an on-demand DynamoDB table. **AWS Lambda:** a Node.js 22 function writing to S3 through an IAM role. | 10/11/2026 | 10/11/2026 | [Lambda with Node.js](https://docs.aws.amazon.com/lambda/latest/dg/lambda-nodejs.html) |

### Week 5 achievements

* A Lambda reading/writing S3 through an IAM role, no access keys.
* For append-only analytics data, S3 + Athena is cheaper than RDS.
