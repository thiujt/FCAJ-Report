---
title : "Demo"
date : 2026-12-24
weight : 10
chapter : false
pre : " <b> 5.10. </b> "
---

#### The live system

**Link:** [https://d24mmvmp0on6hb.cloudfront.net/](https://d24mmvmp0on6hb.cloudfront.net/)

The production stack `aqi-pipeline` has run continuously in Sydney since 14 Dec 2026 and stays up until 31 Dec 2026 so reviewers can open it directly. After submission the team removes it with `cleanup.mjs` (page 5.9).

![Dashboard on CloudFront](/images/5-Workshop/5.4-Publish-and-load-data/dashboard.png)

#### Check on the AWS Console

Region **Asia Pacific (Sydney)**. Screenshots from the team AWS account; the Account ID and contact details are hidden.

1. **CloudWatch → Dashboards → `aqi-pipeline-ops`**: the operations side of the demo, with hourly AQI, alarm states and Lambda runs.

{{< console file="5.7-ops-dashboard.png" alt="The aqi-pipeline-ops dashboard shows hourly AQI, alarm states, Lambda invocations, and pipeline health. The Hanoi AQI alarm was in ALARM at capture time." >}}

#### Demo script (about 3 minutes)

| Step | Action | What you should see |
|---|---|---|
| 1 | Open the CloudFront link | "Updated at …" is less than an hour old. The Lambda runs at minute 5 of every hour |
| 2 | Look at the page header | The background colour follows the AQI level of the selected province |
| 3 | Pick another province in the 34-province ranking | The whole page updates and the address gains `?location=` |
| 4 | Copy the address with `?location=` and open it in a new tab | The page opens on that province, so links can be shared |
| 5 | Scroll to the map | The Hoàng Sa and Trường Sa archipelagos are shown |
| 6 | Scroll to the history section and switch 24 hours / 3 days / 7 days | The chart library only loads when you scroll near this section |
| 7 | Open DevTools → Network and reload | Data comes from one `dashboard.json`; every request stays on the same domain (CSP `default-src 'self'`) |
| 8 | Open the About page | It explains the data source and the AQI scale |

#### Team demo video

A silent demo video recorded by a teammate: **[Watch on Google Drive](https://drive.google.com/file/d/1bhYf30gYSYFySSt0-tzGt7GnEa_jGYs8/view)**. The original was added to the repo on 23 Dec 2026: [demo.mp4](https://github.com/thiujt/AWS-Project/blob/ddb9591e143b94d0f075a0b7a0f035bc6e8b55cb/workshop/demo.mp4)

{{% notice note %}}
The dashboard shown in the video (the Sky UI, the loading/error/stale states, the map) is the part I designed and finished (page 5.5).
{{% /notice %}}
