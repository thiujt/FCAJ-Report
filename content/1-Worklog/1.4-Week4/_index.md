---
title: "Week 4 Worklog"
date: 2026-12-24
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Week 4 goals

* Understand S3 and its storage classes.
* Serve a static website from a private S3 bucket through CloudFront.

**Days at the FCAJ office:** 10 Nov (Tue).

### Tasks this week

| Day | Task | Start date | Completion date | Reference |
| --- | --- | --- | --- | --- |
| Wed | - Buckets, objects, storage classes (Standard, IA, Glacier), versioning | 04/11/2026 | 04/11/2026 | [S3 storage classes](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-class-intro.html) |
| Thu | - Block Public Access, bucket policies, SSE-S3/SSE-KMS | 05/11/2026 | 05/11/2026 | [S3 Block Public Access](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html) |
| Fri–Mon | - **Practice:** static website on S3 <br> - **Practice:** CloudFront + OAC, invalidations, Cache-Control | 06/11/2026 | 09/11/2026 | [CloudFront OAC](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html) |
| Tue · **Office** | - Lifecycle rules, S3 Event Notifications <br> - Asked a mentor to check the CloudFront + OAC setup from this week | 10/11/2026 | 10/11/2026 | [S3 Lifecycle](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html) |

### Achievements

* A static site through CloudFront with Origin Access Control, bucket not public: the basis for the project dashboard.
* Can use lifecycle rules and choose storage classes by cost.
