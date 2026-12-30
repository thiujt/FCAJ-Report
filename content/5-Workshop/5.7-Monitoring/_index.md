---
title : "Monitoring and the Heartbeat alarm lesson"
date : 2026-12-24
weight : 7
chapter : false
pre : " <b> 5.7. </b> "
---

#### Three layers of observability

**Logs.** Log group `/aws/lambda/aqi-pipeline-ingest` keeps 14 days. Each location logs a JSON `city_ingested` or `city_failed` event, and each run ends with `run_completed`, so Logs Insights can filter them directly.

![CloudWatch Logs](/images/5-Workshop/5.6-Monitoring-and-alarms/logs.png)

**Metrics with Embedded Metric Format.** The Lambda never calls `PutMetricData`. It prints one EMF-formatted JSON line to the log and CloudWatch extracts the metrics. No extra IAM permission and no extra latency.

| Metric (namespace `AQIPipeline`) | Meaning |
|---|---|
| `USAQI` (dimension `City`) | AQI for the 5 largest cities: Hanoi, HCMC, Da Nang, Hai Phong, Can Tho |
| `CitiesFailed` | Failed locations in the run |
| `DataAgeMinutes` | Age of the newest data hour, in minutes |

Only those 5 cities have their own `USAQI` metric, so moving to 34 locations added no custom metrics or alarms.

![Metrics](/images/5-Workshop/5.6-Monitoring-and-alarms/metrics.png)

**Operations dashboard** `aqi-pipeline-ops` shows the 5 cities' AQI, alarm states, Lambda invocations and errors, data freshness and recent error logs.

![Operations dashboard](/images/5-Workshop/5.6-Monitoring-and-alarms/ops-dashboard.png)

#### Eight alarms

| Alarm | Fires when |
|---|---|
| `aqi-pipeline-aqi-high-<city>` × 5 | AQI above `AqiThreshold` for 2 consecutive hours |
| `aqi-pipeline-lambda-errors` | The Lambda returns an error |
| `aqi-pipeline-cities-failed` | Any location fails |
| `aqi-pipeline-heartbeat` | The pipeline misses two runs in a row |

Every alarm emails through SNS both on `ALARM` and on return to `OK`.

![Alarm list](/images/5-Workshop/5.6-Monitoring-and-alarms/alarms.png)

![ALARM email](/images/5-Workshop/5.6-Monitoring-and-alarms/alarm-email.png)

#### Check on the AWS Console

Region **Asia Pacific (Sydney)**. Screenshots from the team AWS account; the Account ID and contact details are hidden.

1. **CloudWatch → Alarms**: the stack's eight alarms and their state.

{{< console file="5.7-alarms.png" alt="CloudWatch shows all eight aqi-pipeline alarms in the OK state with actions enabled at capture time" >}}

2. **CloudWatch → Dashboards** → the stack operations dashboard.

{{< console file="5.7-ops-dashboard.png" alt="The aqi-pipeline-ops dashboard shows hourly AQI, alarm states, Lambda invocations, and pipeline health. The Hanoi AQI alarm was in ALARM at capture time." >}}

3. **CloudWatch → Log groups** → the Lambda log: one successful run with all 34 locations.

{{< console file="5.7-logs.png" alt="CloudWatch Logs shows run_completed for the hourly run scheduled at 07:05 UTC on 28 December 2026. Lambda collected data for all 34 locations, recorded no failed locations, and wrote 68 files." >}}

#### Lesson: why the Heartbeat alarm was 4 hours late

The hardest alarm is the one that detects a **stopped pipeline**. A stopped pipeline sends no metrics, and "no data" is easy to mistake for "all fine".

**Original design:** `DataAgeMinutes > 180`, 1-hour period, 2 of 2 periods, `TreatMissingData: breaching`. In theory, two missed runs should trigger it after about 2 hours.

**What happened (test T11, 15 Dec, QA stack):** the schedule stopped at 10:49:26 but the alarm only fired at 14:50:34, **about 4 hours late**.

**Root cause.** When the latest periods have no data, CloudWatch does not treat them as breaching straight away. It looks further back than the evaluation periods for older datapoints, and those were all "good". `TreatMissingData` only applies once that whole look-back range is empty, which took roughly twice as long as planned.

**The fix (16 Dec).** Stop letting CloudWatch decide what an empty period means: use metric math to **fill every empty period with a value**.

```yaml
Metrics:
  - Id: age
    MetricStat: { Metric: { Namespace: AQIPipeline, MetricName: DataAgeMinutes }, Period: 900, Stat: Maximum }
    ReturnData: false
  - Id: filled
    Expression: FILL(age, 181)     # an empty 15-minute period counts as data 181 minutes old
    ReturnData: true
Threshold: 180
EvaluationPeriods: 9
DatapointsToAlarm: 9               # 9 × 15 minutes = 2 h 15 min
```

The short 15-minute period makes the timing precise. With 9 of 9 required, **one** missed run (about 4 empty periods) does not alarm, while **two** do.

**Verification.** A teammate retested on the QA stack on 17 Dec: the alarm fired after **2 h 15 min 17 s** and returned to `OK` about **26 seconds** after the recovery run. The new rule reached production at 23:13 on 17 Dec and stayed `OK` through the following runs.

![Heartbeat after the fix](/images/5-Workshop/heartbeat.png)

{{% notice tip %}}
For "silence means trouble" alarms, do not rely on `TreatMissingData` alone. **Test for real by stopping the data source** and timing it. `set-alarm-state` only tests the email, not the alarm logic.
{{% /notice %}}

##### On the AWS Console

1. The **Heartbeat** alarm: its graph and the `FILL(age,181)` metric math.

{{< console file="5.7-heartbeat.png" alt="The 12-hour aqi-pipeline-heartbeat graph shows the 180-minute threshold and the OK state timeline" >}}

{{< console file="5.7-heartbeat-details.png" alt="Heartbeat configuration uses FILL(age, 181), a 15-minute period, and an alarm threshold above 180 minutes for nine consecutive data points" >}}

#### Try it yourself

```bash
# Email test only (does not test the alarm logic)
aws cloudwatch set-alarm-state --alarm-name aqi-pipeline-aqi-high-hanoi \
  --state-value ALARM --state-reason "Workshop test" --profile fcaj-workshop --region ap-southeast-2

# Real Heartbeat test: disable the schedule, wait about 2 h 15 min, then enable it again
sam deploy --parameter-overrides AlertEmail=<email> ScheduleState=DISABLED
sam deploy --parameter-overrides AlertEmail=<email> ScheduleState=ENABLED
```
