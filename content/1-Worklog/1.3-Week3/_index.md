---
title: "Week 3 Worklog"
date: 2026-12-24
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Week 3 goals (05/11/2026 – 11/11/2026)

* Serve a static website from a private S3 bucket through CloudFront.
* Choose a database type for a given problem.

### Tasks this week

| Day | Task | Start date | Completion date | Reference |
| --- | --- | --- | --- | --- |
| Thu | - S3: buckets, storage classes, versioning, lifecycle, Block Public Access, SSE-S3 | 05/11/2026 | 05/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| Fri–Mon | - **Practice:** static website on S3 behind CloudFront + OAC <br> - Cache-Control and CloudFront invalidations | 06/11/2026 | 09/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| Tue | - **Practice:** RDS MySQL in a private subnet, connected from EC2 | 10/11/2026 | 10/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| Wed | - **Practice:** DynamoDB (partition key, sort key, on-demand) <br> - Compared costs, cleaned up the lab | 11/11/2026 | 11/11/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Achievements

* A static site through CloudFront with Origin Access Control, bucket not public: the basis for the project dashboard.
* Created RDS MySQL in a private subnet and an on-demand DynamoDB table.
* Realised that for append-only data read for analytics, S3 + Athena is cheaper than RDS.
