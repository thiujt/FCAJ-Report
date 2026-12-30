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

### 3. Goals and scope

*Measurable goals*

| Goal | Measure | Result by 24 Dec |
|---|---|---|
| Data updates on schedule | The Lambda runs at minute 5 of every hour and writes all 34 locations | 218/218 runs from 14 Dec 21:05 to 23 Dec 22:05 |
| History to analyse | 90-day backfill partitioned by `city`/`dt` | 3,060 partitions |
| Cheap, bounded queries | Each Athena query scans under 10 MB | The heaviest query scanned 8,250,144 bytes |
| Detect a stopped pipeline | Heartbeat enters ALARM within about 2–3 hours and notifies via SNS | On QA the alarm entered ALARM after 2 h 15 min 17 s (test T11, after the fix). ALARM and OK emails were tested separately in T12 |
| Viewers know when data is old | The site warns when data is over 2 hours old | Checked in tests T18 and T19 |
| Cost within limits | Below the USD 10/month AWS Budget | USD 0.184 month-to-date on 23 Dec |
| Rebuild and remove | One command to deploy, one to delete | QA stack removed with `cleanup.mjs` |

*In scope*

+ Hourly AQI (US EPA), PM2.5, PM10 and the main gases for 34 representative locations.
+ An S3 data lake queried with SQL in Athena.
+ A static bilingual (Vietnamese/English) dashboard that works on phones, with a map that includes the Hoàng Sa and Trường Sa archipelagos.
+ Monitoring, email alerts, tests T01–T20, cost reconciliation, and a workshop to rebuild it.

*Out of scope*

+ Ground-station measurements and health advice.
+ Forecasting and machine learning.
+ User accounts, sign-in, a public API.
+ Multiple Regions or an availability commitment (SLA).

### 4. Solution architecture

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

### 5. Plan and timeline

*Phases and acceptance gates*

| Phase | Work | Acceptance gate |
|---|---|---|
| Phase 0–1 | Topic, Budget, data design, diagram, local tests | The project owner approves the design |
| Phase 2 | Ingest Lambda, Scheduler, S3, IAM | Two consecutive runs write complete data |
| Phase 3–5 | 90-day backfill, Athena, CloudWatch, SNS | 7 queries run; alarms send email |
| Phase 6 | S3 + CloudFront dashboard | Works on a 375 px phone and on desktop |
| Phase 7 | Tests T01–T20, 7-day continuous run, cost reconciliation | No severe defects; cost within Budget |
| Phase 8 | Workshop, demo video, report, cleanup | Records submitted; all resources removed |

*Actual timeline*

| Date | Work | Milestone |
|---|---|---|
| 2–3 Dec | Chose the topic, wrote Master Plan v2.2, USD 6.21/month estimate | Phase 0 |
| 4 Dec | Created the team repo, took over the code (PR #1), reviewed PR #2, set the deploy-turn rule | Phase 1 approved |
| 8 Dec | Merged PR #3–#5: robust ingest, UI, 34 provinces and cities. Settled on the Sky UI | 49/49 tests pass |
| 14 Dec | Deployed stack `aqi-pipeline` in Sydney, 90-day backfill | Phases 2–6: two consecutive runs with all 34 locations |
| 15–17 Dec | Tests on a QA stack. T11 exposed the Heartbeat alarm bug, fixed on 16 Dec, rolled out to production at 23:13 on 17 Dec | T11 passes |
| 14–23 Dec | Continuous production run | 218/218 runs, Phase 7 |
| 23 Dec | Cost Explorer and Budget reconciliation | USD 0.06514 for the first 7 days |
| 24–30 Dec | Acceptance records, workshop, personal report, demo | Phase 8 |
| 31 Dec | Submit the report, delete the production stack with `cleanup.mjs` | End |

The team works in **turns**: only one member operates on the shared stack at a time, and the current holder is recorded in the project status document. The AWS account used for the project belongs to a teammate.

### 6. Budget and cost

*6.1 Estimate by service*

Built with AWS Pricing Calculator (estimate `FCAJ-AQI-Pipeline-Sydney-Phase-0`) at Sydney (`ap-southeast-2`) list prices for 30 days, **before Free Tier and credits**. Initial design: 5 cities.

| Service | Assumed monthly volume | USD/month | Share |
|---|---|---:|---:|
| CloudWatch | 7 custom metrics (2.10), 8 alarms (0.80), 1 dashboard (3.00), logs and Logs Insights | 5.9716 | 96.2% |
| CloudFront | 1 GB out to Asian viewers, 20,000 HTTPS requests | 0.1440 | 2.3% |
| S3 Standard | 0.05 GB-month, 9,000 PUT/LIST, 20,000 GET | 0.0596 | 1.0% |
| Lambda Arm64 | 750 runs × 8 s × 256 MB | 0.0202 | 0.3% |
| Athena | 200 queries × 10 MB minimum | 0.0100 | 0.2% |
| SNS | 100 requests, 100 emails | 0.0021 | < 0.1% |
| EventBridge Scheduler | 750 invocations | 0.0009 | < 0.1% |
| **Total** | | **6.21** | 100% |

*6.2 Scaling to 34 locations*

| Change from the 5-city design | Extra USD |
|---|---:|
| CloudFront: data out from 1 to 6 GB (`dashboard.json` is about 290 KB) | 0.6000 |
| S3: more PUTs for 34 locations, one 90-day backfill, storage up to 0.5 GB-month | 0.2553 |
| CloudWatch: extra log allowance | 0.0703 |
| Lambda: run time from 8 to 30 seconds | 0.0550 |
| **Total after scaling** | **≈ USD 7.19/month** |

*6.3 Actual versus estimate*

| | USD |
|---|---:|
| 34-location estimate, prorated to 7 days | ≈ 1.68 |
| **Cost Explorer 15–21 Dec (UTC), whole account, before credits** | **0.06514** |
| After credits | 0.00 |
| AWS Budget month-to-date on 23 Dec | 0.184 / 10 |

*Observations*

+ Almost the whole estimate is CloudWatch; the dashboard alone is USD 3, nearly half the total. Data processing (Lambda, S3, Athena, Scheduler) is under USD 0.10/month, as expected from choosing serverless over EC2.
+ The actual cost is about 25 times lower than the estimate. The main reason is most likely that the estimate ignores the CloudWatch free tier (custom metrics, alarms and dashboards each have a monthly free allowance), and CloudWatch is the largest line.
+ Cost Explorer covers the whole account, QA stack included, so production cannot yet be separated.
+ To cut cost once the free tier no longer applies: drop the CloudWatch dashboard first (the website and alarms cover it) and keep the alarms.

The AWS Budget is USD 10/month with alerts at USD 5 and USD 10.

### 7. Risks and mitigations

| Risk | Impact | Mitigation |
|---|---|---|
| Open-Meteo fails or is slow | An hour of data is missing | Timeouts and retries; one failed location does not fail the run; whole days are rewritten, so gaps fill themselves |
| The pipeline stops silently | The dashboard shows old numbers | Heartbeat alarm treats missing data as a failure; the web marks stale data |
| Cost overrun | Credits are used up | Budget, Athena scan cap, 14-day log retention |
| Data or key exposure | Security risk | Private buckets, OAC, least-privilege IAM, no keys in git |
| Two members deploy at once | Stacks overwrite each other | Deploy-turn rule |

### 8. Expected outcomes

- A public dashboard updated hourly for 34 provinces and cities, in Vietnamese and English, usable on phones.
- A history store that answers SQL questions such as peak PM2.5 hours or days above the WHO guideline.
- Email alerts for high AQI and for a stopped pipeline.
- A bilingual Workshop that lets others rebuild the system from scratch and clean it up afterwards.
