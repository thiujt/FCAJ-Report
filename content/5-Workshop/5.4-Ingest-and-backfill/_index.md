---
title : "Ingest and backfill"
date : 2026-12-24
weight : 4
chapter : false
pre : " <b> 5.4. </b> "
---

The `aqi-pipeline-ingest` Lambda has two modes: `hourly` (invoked by the Scheduler) and `backfill` (invoked by a script to load history).

#### What one `hourly` run does

1. Reads the 34 locations from `src/ingest/locations.json`.
2. Calls Open-Meteo in batches of 8 parallel requests, each with a timeout and retries on network errors.
3. Validates the response: expected fields only, future hours dropped.
4. Rewrites **yesterday and today** for every location in the data bucket: 68 files for 34 locations.
5. Builds `data/dashboard.json` (7 days, about 290 KB) and writes it to the web bucket with `Cache-Control: max-age=300`.
6. Logs one JSON event per location and one EMF metric line for the run.

One failed location does not fail the run: it keeps its previous values and is marked `stale` in the JSON. If **all 34** fail, the Lambda reports an error and **does not overwrite** `dashboard.json`, so viewers keep the last good version.

#### Step 1 · Publish the website first

```bash
node scripts/deploy-web.mjs
```

The script uploads only `index.html`, `about.html` and `assets/`, sets the right `Content-Type` for each file and creates a CloudFront invalidation. Caching is covered in chapter 5.5.

![deploy-web](/images/5-Workshop/5.4-Publish-and-load-data/deploy-web.png)

#### Step 2 · Load 90 days of history

```bash
node scripts/backfill.mjs
```

The script splits the work into 30-day × 8-location chunks, 15 Lambda calls in total. It stops at **the day before yesterday**, because the hourly schedule covers yesterday and today. The Lambda rejects reversed ranges, future dates and ranges longer than 92 days, and logs the reason as `backfill_rejected`.

![Backfill result](/images/5-Workshop/5.4-Publish-and-load-data/backfill.png)

Result on AWS: **3,060 partitions** (34 locations × 90 days).

#### Step 3 · No need to wait for minute 05

```bash
aws lambda invoke --function-name aqi-pipeline-ingest \
  --cli-binary-format raw-in-base64-out --payload '{"mode":"hourly"}' \
  --profile fcaj-workshop --region ap-southeast-2 out.json && cat out.json
```

Expected: `"citiesOk": 34`, `"citiesFailed": []`, `"filesWritten": 68`.

#### Step 4 · Check S3 and the schedule

![Raw data in S3](/images/5-Workshop/5.4-Publish-and-load-data/s3-raw.png)

Schedule `aqi-pipeline-hourly` uses `cron(5 * * * ? *)` in the `Asia/Ho_Chi_Minh` time zone:

![EventBridge Scheduler](/images/5-Workshop/5.4-Publish-and-load-data/scheduler.png)

During the real run, CloudWatch recorded **218/218 hourly slots** from 21:05 on 14 Dec to 22:05 on 23 Dec 2026, each with all 34 locations and 68 files.

#### Check on the AWS Console

Region **Asia Pacific (Sydney)**. Screenshots from the team AWS account; the Account ID and contact details are hidden.

1. **Lambda → Functions** → `aqi-pipeline-ingest` → **Configuration → General configuration**: 256 MB of memory, two-minute timeout. Node.js 22 and arm64 are set in the SAM template.

{{< console file="5.4-lambda.png" alt="Lambda General configuration · 256 MB of memory and a two-minute timeout" >}}

2. **EventBridge → Scheduler → Schedules**: `cron(5 * * * ? *)`, time zone `Asia/Ho_Chi_Minh`, Enabled.

{{< console file="5.4-scheduler.png" alt="EventBridge Scheduler · runs at minute 05 of each hour in Asia/Ho_Chi_Minh" >}}

3. **S3** → data bucket → `raw/`: the `city=…/dt=…` folders.

{{< console file="5.4-s3-raw.png" alt="Amazon S3 · daily partitions under city=hanoi/" >}}

