---
title: "Blogs Posted"
date: 2026-12-24
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

<!-- TODO: replace with links to the posts actually published on AWS Study Group -->

Three team blog posts drawn from the Vietnam Air Quality Pipeline project:

### [Blog 1 - Building a serverless data pipeline with Lambda, S3 and Athena](3.1-Blog1/)
Scheduling a Lambda every hour, storing raw data under `city`/`dt` partitions in S3 and querying it with Athena partition projection, with no crawler.

### [Blog 2 - Hosting a secure static dashboard with S3, CloudFront and OAC](3.2-Blog2/)
Keeping the bucket private, serving it through CloudFront Origin Access Control, a strict Content Security Policy and planning caching before shipping UI fixes.

### [Blog 3 - Monitoring a pipeline with CloudWatch Embedded Metric Format and alarms](3.3-Blog3/)
Emitting metrics with EMF, and the lesson of a Heartbeat alarm that fired 4 hours late: using `FILL()` for missing periods.
