---
title : "Overview and architecture"
date : 2026-12-24
weight : 1
chapter : false
pre : " <b> 5.1. </b> "
---

#### Questions the system answers

+ **Right now:** what is the AQI in my province, which category is it in, and which province is worst?
+ **Recent days:** how do AQI and PM2.5 change hour by hour, and which hour of the day is usually worst?
+ **Long term:** over 90 days, how many days did each province exceed the WHO 24-hour PM2.5 guideline (15 µg/m³)?

The dashboard answers the first two. The third is SQL in Athena.

The source is the [Open-Meteo Air Quality API](https://open-meteo.com/en/docs/air-quality-api), a free API that serves output from the European **CAMS model**. Because it is model data, values can differ from the nearest ground station. Each province uses one representative coordinate, usually its administrative centre.

#### Architecture diagram

![Architecture of the 34-location system in Sydney](/images/5-Workshop/5.1-Workshop-overview/architecture.png)

Source files: [architecture.drawio](/images/5-Workshop/5.1-Workshop-overview/architecture.drawio) · [architecture.xml](/images/5-Workshop/5.1-Workshop-overview/architecture.xml)

| Step | Where | What happens |
|---|---|---|
| ① | EventBridge Scheduler | At minute 05 of every hour (Vietnam time) it invokes Lambda with `{"mode":"hourly"}` |
| ② | Lambda ↔ Open-Meteo | Fetches 34 locations in 5 batches of up to 8 parallel requests |
| ③ | Lambda → S3 data bucket | Rewrites yesterday and today for each location as JSON Lines |
| ④ | Lambda → S3 web bucket | Writes one `data/dashboard.json` with 7 days for all 34 locations |
| ⑤ | CloudFront → browser | Serves HTML/CSS/JS and the JSON over HTTPS; the bucket is never public |
| — | Athena + Glue | SQL directly on the data bucket |
| — | CloudWatch + SNS | Logs and metrics, alarms, email |

#### Check on the AWS Console

Region **Asia Pacific (Sydney)**. Screenshots from the team AWS account; the Account ID and contact details are hidden.

1. **CloudFormation → Stacks → `aqi-pipeline` → Resources**: all 26 resources in the diagram above come from one SAM stack.

{{< console file="5.3-cfn-resources.png" alt="CloudFormation Resources · aqi-pipeline lists 26 resources" >}}

#### How the data is laid out

```text
raw/air_quality/city=hanoi/dt=2026-12-20/data.jsonl   ← 24 lines, one per hour
raw/air_quality/city=hanoi/dt=2026-12-21/data.jsonl
...
data/dashboard.json                                    ← web bucket, overwritten hourly
```

Each run rewrites **whole days** instead of appending one line. Reruns never create duplicates, and a missed hour is filled by the next run. The `city=`/`dt=` naming lets Athena use partition projection (chapter 5.6).

#### My role in the project

| Area | What I did |
|---|---|
| Coordination | Repository owner. Approved Phase 1 and the first deployment. Set the **deploy-turn** rule so one person at a time touches the stack. Reviewed and merged PRs #3–#5 and integrated branches into `integration/phase-7` |
| Dashboard | Redesigned the UI twice (4 Dec and the "Sky" design on 8 Dec). Added the Hoàng Sa and Trường Sa archipelagos to the map |
| Monitoring | Found why the Heartbeat alarm fired 4 hours late and rewrote the rule (chapter 5.7) |
| Documentation | Wrote the first bilingual Workshop draft and redrew the architecture diagram for the 34-location stack |

The teammate holding the deploy turn ran the AWS deployment and the verification on the real account; this workshop records those results.
