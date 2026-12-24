---
title: "Workshop"
date: 2026-12-24
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

# An air quality dashboard for 34 Vietnamese provinces on AWS Serverless

This workshop rebuilds the system made by team nice: from an empty repository to a public website that updates every hour, followed by a complete cleanup. The system ran for real in the Sydney Region (`ap-southeast-2`) from 14 December 2026, and every number here comes from that run.

The chapters follow the path of the data: **fetch → store → display → analyse → monitor**. Chapters 5.5 (dashboard) and 5.7 (Heartbeat alarm) cover the parts I designed and fixed myself, so they go into more depth.

{{% notice info %}}
**Live demo:** [https://d24mmvmp0on6hb.cloudfront.net/](https://d24mmvmp0on6hb.cloudfront.net/) (online until 31 Dec 2026) · **Source code:** [github.com/thiujt/AWS-Project](https://github.com/thiujt/AWS-Project)
{{% /notice %}}

#### What you will do

+ Run a Lambda function every hour with EventBridge Scheduler.
+ Store data in S3 under `city`/`dt` partitions and query it with Athena without a crawler.
+ Serve a static website from a private S3 bucket through CloudFront with Origin Access Control.
+ Design a dashboard that reads a single JSON file, works on phones and respects a strict Content Security Policy.
+ Emit metrics with Embedded Metric Format, alarm when the pipeline stops and receive email through SNS.
+ Estimate cost, compare it with the real bill and remove every resource.

#### Contents

1. [Overview and architecture](5.1-Overview/)
2. [Prerequisites](5.2-Prerequisite/)
3. [Deploy the infrastructure with AWS SAM](5.3-Deploy-stack/)
4. [Ingest and backfill](5.4-Ingest-and-backfill/)
5. [Public dashboard on CloudFront](5.5-Web-dashboard/)
6. [Analyse with Athena](5.6-Athena/)
7. [Monitoring and the Heartbeat alarm lesson](5.7-Monitoring/)
8. [Testing, cost and security](5.8-Testing-cost-security/)
9. [Cleanup and conclusion](5.9-Cleanup/)
10. [Demo](5.10-Demo/)
11. [Troubleshooting](5.11-Troubleshooting/)

**Cost:** estimate ≈ USD 7.19 for 30 days; Cost Explorer measured USD 0.06514 for the first 7 days, before credits. Details on [page 5.8](5.8-Testing-cost-security/).
