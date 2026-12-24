---
title : "Testing, cost and security"
date : 2026-12-24
weight : 8
chapter : false
pre : " <b> 5.8. </b> "
---

#### Test matrix T01–T20

The plan has 20 cases. Anything that breaks the system on purpose (stopping the schedule, breaking the API, probing IAM) ran on a **separate QA stack** that was deleted afterwards; production was never touched.

| Group | Cases | Result |
|---|---|---|
| Ingest | T01–T02 scheduled run, repeated run in the same hour | Pass · no duplicate hours, stable S3 keys |
| Source failure | T03 all 34 fail · T04 one fails | Pass · dashboard kept, error alarm emailed · the other 33 still written |
| Data | T05–T06 malformed response, future hours | Pass (unit tests) |
| Backfill | T07 valid · T08 invalid input | Pass · 3,060 partitions · rejected with logged reason |
| Athena | T09 partition pruning · T10 workgroup | Pass |
| Monitoring | T11 Heartbeat · T12 high AQI | **Failed** at first (4 h late); passed after the fix (chapter 5.7) · Pass |
| Permissions | T13 Lambda tries to read raw, delete, write `index.html` | Pass · `AccessDenied` |
| Web | T14–T16 direct S3, raw through CloudFront, HTTP | Pass · 403 and 301 to HTTPS |
| UI | T17 AQI levels · T18 stale data · T19 broken JSON · T20 375 px mobile and stack rebuild | Pass |

{{% notice note %}}
Report the failed case too. T11 was the most valuable test: testing only with `set-alarm-state` would never have revealed the late alarm.
{{% /notice %}}

#### Cost: estimate versus reality

![AWS Pricing Calculator](/images/5-Workshop/5.7-Cost-and-security/pricing-calculator.png)

| | Value |
|---|---:|
| 30-day estimate, 34 locations, list prices | ≈ USD 7.19 |
| Scaled to 7 days | ≈ USD 1.68 |
| **Cost Explorer 15–21 Dec (UTC), whole account, before credits** | **USD 0.06514** |
| After credits | USD 0.00 |
| AWS Budget month-to-date on 23 Dec | USD 0.184 / USD 10 |

![Cost Explorer](/images/5-Workshop/5.7-Cost-and-security/billing.png)

The real cost is far below the estimate, which uses list prices and an assumed load. The measurement covers the whole account (QA stack included), so it cannot yet be split per stack. In the estimate CloudWatch is the largest item (about 96%); to cut cost, drop the CloudWatch dashboard first and keep the alarms.

#### Check on the AWS Console

Region **Asia Pacific (Sydney)**. Screenshots from the team AWS account, Account ID masked.

1. **Billing and Cost Management → Cost Explorer**: daily cost 15–21 Dec 2026.

{{< console file="5.8-cost-explorer.png" alt="Billing and Cost Management → Cost Explorer" >}}

2. **Pricing Calculator → Saved estimates**: estimate `FCAJ-AQI-Pipeline-Sydney-Phase-0`.

{{< console file="5.8-pricing-calculator.png" alt="Pricing Calculator → Saved estimates" >}}

#### Security

| Principle | Applied as |
|---|---|
| Least privilege | The Lambda role writes only `raw/air_quality/*`, reads/writes only `data/dashboard.json` and writes its own logs. The Scheduler role may invoke one function only |
| No keys in code | Lambda uses an IAM role; the CLI uses short-lived credentials |
| Private S3 | Block Public Access, SSE-S3, `BucketOwnerEnforced`, a policy that denies non-TLS requests |
| Web | CloudFront OAC, HTTPS only, CSP `default-src 'self'`, HSTS, `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy` |
| No surprise bills | Budget, Athena 10 MB per query, 14-day logs, 7-day Athena results |

#### Well-Architected mapping

| Pillar | Key points |
|---|---|
| Operational Excellence | Infrastructure as code, operations dashboard, deploy/backfill/cleanup scripts |
| Security | As above |
| Reliability | Retries with timeouts, one failure does not spread, whole-day rewrites, Heartbeat |
| Performance Efficiency | Arm64, batched parallel calls, edge caching, partition pruning |
| Cost Optimization | Nothing idles, scan cap, log lifecycle |
| Sustainability | Runs seconds per hour, Arm64 |
