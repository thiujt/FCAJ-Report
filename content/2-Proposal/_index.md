---
title: "Proposal"
date: 2026-12-24
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# Vietnam Air Quality Pipeline
## A serverless system that collects, analyses and publishes air quality for 34 provinces and cities

### 1. Summary

The project builds an automated system on AWS. Every hour it fetches air quality readings for 34 locations, one for each Vietnamese province or city. It keeps the history in an Amazon S3 data lake, lets analysts query it with SQL in Amazon Athena and publishes a bilingual dashboard through Amazon CloudFront. There are no servers. The whole infrastructure is described in AWS SAM, so one command builds it and one command removes it. The expected cost is under USD 10 per month.

### 2. Problem

*Current situation*

In winter, PM2.5 in Hanoi and many northern provinces often exceeds the WHO guideline. People want a quick answer to "is the air OK today?" and want to know which hours tend to be worst. Today the numbers are spread over several apps that rarely show history and almost never allow your own queries.

*Proposed solution*

Collect CAMS model data through the Open-Meteo Air Quality API (free, no API key) and store it as-is per location and per day. Build one summary JSON file for a static dashboard. Email the operator when AQI crosses a threshold or when the pipeline stops running.

*Stated limitation*

The data comes from an atmospheric model, not from ground stations. The dashboard says so and gives no medical advice.

### 3. Solution architecture

![Proposed architecture](/images/2-Proposal/architecture.png)

| Component | AWS service | Why |
|---|---|---|
| Scheduling | Amazon EventBridge Scheduler | Cron in the `Asia/Ho_Chi_Minh` time zone, no server |
| Processing | AWS Lambda (Node.js 22, Arm64) | Runs a few seconds per hour, billed per run |
| Storage | Amazon S3 (2 buckets) | Raw data and website kept apart for tighter permissions |
| Data catalog | AWS Glue Data Catalog | Partition projection, no crawler |
| Analytics | Amazon Athena | SQL directly on S3, capped at 10 MB per query |
| Web delivery | Amazon CloudFront + OAC | Web bucket stays private, HTTPS only |
| Monitoring | Amazon CloudWatch + SNS | Logs, EMF metrics, alarms and email |
| Infrastructure as code | AWS SAM / CloudFormation | Repeatable build and cleanup |

**Not used:** EC2 (wasteful for a job that runs seconds per hour), API Gateway (the dashboard only needs one static JSON file), RDS/DynamoDB (Athena on S3 covers the analysis), Glacier (the data is so small that retrieval fees outweigh the savings).

### 4. Delivery plan

| Phase | Scope | Acceptance gate |
|---|---|---|
| Phase 0–1 | Topic, Budget, data design, diagram, local tests | Project owner approves the design |
| Phase 2 | Ingest Lambda, Scheduler, S3, IAM | Two consecutive runs write complete data |
| Phase 3–5 | 90-day backfill, Athena, CloudWatch, SNS | 7 queries run, alarms send email |
| Phase 6 | S3 + CloudFront dashboard | Works at 375 px mobile and on desktop |
| Phase 7 | Tests T01–T20, 7-day continuous run, cost check | No critical defects, cost within Budget |
| Phase 8 | Workshop, demo video, cleanup | All resources removed, Billing checked |

The team works in **turns**: only one member touches the shared stack at a time, and the current holder is recorded in the project status document.

### 5. Estimated budget

AWS Pricing Calculator, 30 days in the Sydney Region (`ap-southeast-2`), before credits and Free Tier:

| Scope | Estimate |
|---|---:|
| Initial design, 5 cities | ≈ USD 6.21/month |
| Extended to 34 locations, with one 90-day backfill | ≈ USD 7.19/month |

About 96% of the cost is CloudWatch (USD 3 for the dashboard plus custom metrics). Lambda, S3 and Athena together stay under USD 0.10. An AWS Budget of USD 10/month alerts at USD 5 and USD 10.

### 6. Risks and mitigations

| Risk | Impact | Mitigation |
|---|---|---|
| Open-Meteo fails or is slow | An hour of data is missing | Timeouts and retries; one failed location does not fail the run; whole days are rewritten, so gaps fill themselves |
| The pipeline stops silently | The dashboard shows old numbers | Heartbeat alarm treats missing data as a failure; the web marks stale data |
| Cost overrun | Credits are used up | Budget, Athena scan cap, 14-day log retention |
| Data or key exposure | Security risk | Private buckets, OAC, least-privilege IAM, no keys in git |
| Two members deploy at once | Stacks overwrite each other | Deploy-turn rule |

### 7. Expected outcomes

- A public dashboard updated hourly for 34 provinces and cities, in Vietnamese and English, usable on phones.
- A history store that answers SQL questions such as peak PM2.5 hours or days above the WHO guideline.
- Email alerts for high AQI and for a stopped pipeline.
- A bilingual Workshop that lets others rebuild the system from scratch and clean it up afterwards.
