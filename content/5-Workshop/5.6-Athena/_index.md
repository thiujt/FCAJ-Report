---
title : "Analyse with Athena"
date : 2026-12-24
weight : 6
chapter : false
pre : " <b> 5.6. </b> "
---

The dashboard keeps only 7 days. Longer questions are answered with SQL that runs directly on the JSON Lines files in S3.

#### Why no Glue crawler is needed

Table `aqi_db.air_quality_hourly` uses **partition projection**: Athena derives the `city=…/dt=…` partitions from the table properties (the 34 `city` codes and a date range starting at `ProjectionStartDate`). A new day needs no crawler and no `MSCK REPAIR TABLE`.

#### A workgroup with limits

Select workgroup **`aqi-pipeline-wg`** in the Query editor:

+ Results always go to `athena-results/` in the data bucket, encrypted with SSE-S3 and deleted after 7 days.
+ **Each query may scan at most 10 MB.** Above that Athena cancels the query, so nobody can scan the whole bucket by accident.

![Workgroup and table](/images/5-Workshop/5.5-Query-with-Athena/workgroup.png)

#### Seven sample queries

The files are in `athena/queries/`:

| File | Question |
|---|---|
| `q1_latest_by_city.sql` | Latest AQI per location |
| `q2_hourly_pattern.sql` | Which hour of the day has the highest PM2.5 |
| `q3_city_ranking.sql` | Ranking by average PM2.5 |
| `q4_weekday_vs_weekend.sql` | Weekdays versus weekends |
| `q5_who_days.sql` | Days with 24-hour average PM2.5 above 15 µg/m³ |
| `q6_daily_trend.sql` | Daily trend |
| `q7_completeness.sql` | Does every day have 24 hours |

![Q1 result](/images/5-Workshop/5.5-Query-with-Athena/q1.png)

![Q5 result](/images/5-Workshop/5.5-Query-with-Athena/q5.png)

#### Staying under 10 MB

On AWS, Q2 and Q3 each scanned **8,250,144 bytes**, under the cap. With 34 locations × 90 days, Q4–Q6 read about 24 MB and are cancelled. Run them in groups of up to 8 locations and combine the results:

```sql
WHERE city IN ('hanoi', 'hcm', 'danang', 'haiphong', 'cantho', 'hue', 'cao_bang', 'tuyen_quang')
  AND dt >= date_format(current_date - INTERVAL '90' DAY, '%Y-%m-%d')
```

Always filter on `dt` (and `city` when possible). One day of Hanoi scans about 8 KB; all of Hanoi's history scans about 716 KB. This is test case T09.

![An analysis result](/images/5-Workshop/analysis.png)

#### Check on the AWS Console

Region **Asia Pacific (Sydney)**. Screenshots from the team AWS account, Account ID masked.

1. **Athena → Query editor**: run a sample query and see the results and **Data scanned**.

{{< console file="5.6-athena-query.png" alt="Athena → Query editor" >}}

2. **Athena → Workgroups** → the project workgroup: the 10 MB per-query scan limit.

{{< console file="5.6-athena-workgroup.png" alt="Athena → Workgroups → the project workgroup" >}}

3. **Glue → Data Catalog → Tables** → the data table: **Table properties** with the `projection.*` keys.

{{< console file="5.6-glue-table.png" alt="Glue → Data Catalog → Tables → the data table" >}}

