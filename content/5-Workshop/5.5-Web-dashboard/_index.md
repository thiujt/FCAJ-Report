---
title : "Public dashboard on CloudFront"
date : 2026-12-24
weight : 5
chapter : false
pre : " <b> 5.5. </b> "
---

This is the part I owned. This chapter explains why the dashboard is built the way it is, as well as how to deploy it.

#### Design constraints

| Constraint | Consequence for the UI |
|---|---|
| No API, only one `dashboard.json` | The map, ranking and charts are all built in the browser from one download |
| CloudFront sends CSP `default-src 'self'` | No CDN, Google Fonts or third-party scripts. Chart.js and the fonts (Be Vietnam Pro, Bricolage Grotesque) are self-hosted in `assets/` |
| Most visitors are on phones | Designed from 375 px up. A ranked list of 34 provinces replaces a wide table |
| Model data that can go stale | "Updated at …" is always visible. Older than 2 hours shows a stale-data warning |
| Vietnamese and foreign visitors | Vietnamese/English switch on the page, remembered in `localStorage` |

#### The "Sky" design

See it live: [https://d24mmvmp0on6hb.cloudfront.net/](https://d24mmvmp0on6hb.cloudfront.net/)

![Dashboard on CloudFront](/images/5-Workshop/5.4-Publish-and-load-data/dashboard.png)

I went through two design rounds. The first (4 Dec) used bordered metric cards. It looked like many template dashboards and did not make the AQI category stand out, so I redid it. The second (8 Dec) is the **Sky** design:

+ **The page header is a night sky** whose colour follows the AQI category of the selected province (green → yellow → orange → red → purple), so you can tell good from bad air at a glance.
+ **A national distribution bar** shows how many provinces are in each AQI category.
+ **A ranked list of 34 provinces** sorted by AQI. Selecting one updates the whole page and adds `?location=` to the address, so a province can be shared.
+ **An SVG map of Vietnam** that includes the **Hoàng Sa and Trường Sa archipelagos** with bilingual labels.
+ **Charts** of the hourly trend (24 hours, 3 days, 7 days) and of the hours with the highest average PM2.5.
+ Scroll-in animations, all switched off when the system sets `prefers-reduced-motion`.

Colours and labels follow the US EPA AQI scale. The classifier has unit tests at the boundaries 50/51, 100/101 and 150/151 (test case T17).

#### States the page must handle

| Situation | What the page shows |
|---|---|
| Loading | A "Loading" status line; figures are not shown yet |
| One province failed in the latest run | That province is marked stale; the others are normal |
| All data older than 2 hours | A stale-data banner with a **See more** explanation |
| Broken or empty JSON, or no network | An error message with a **Retry** button; the page does not break |

These states are covered by test cases T18 and T19 (chapter 5.8).

#### Publishing to CloudFront, and caching

```bash
node scripts/deploy-web.mjs
```

The JS/CSS file names carry no version hash. HTML, CSS and JS therefore have to refresh together, or a browser can combine new HTML with old JS. The script sets:

| Files | `Cache-Control` |
|---|---|
| `.html`, `.css`, `.js` | `public, max-age=60` |
| Fonts, images | `public, max-age=86400` |
| `data/dashboard.json` (written by Lambda) | `public, max-age=300` |

After uploading it invalidates `/`, `/index.html`, `/about.html` and `/assets/*`.

{{% notice info %}}
**Lesson.** The first version cached every file for 24 hours. When the team fixed the browser Back/Forward behaviour, visitors kept the old `app.js` until an invalidation. I cut the HTML/CSS/JS cache to 60 seconds. A teammate later made readings appear first and charts load only when scrolled into view; that version is running in production (checked on 24 Dec).
{{% /notice %}}

#### Performance after optimisation

A teammate measured with Lighthouse 12.8 (mobile mode) on 23 Dec 2026, comparing the versions before and after optimisation on the same machine with the same 34-location sample data, three runs each:

| Metric | Before | After |
|---|---:|---:|
| Performance score | 69/100 | 98/100 |
| First Contentful Paint (FCP) | 2.37 s | 1.47 s |
| Largest Contentful Paint (LCP) | 3.98 s | 1.99 s |
| Total Blocking Time (TBT) | 660 ms | 120 ms |
| Initial transfer | 431,720 bytes | 163,258 bytes |
| Font files | 15 | 3 |

The three runs after optimisation scored 98, 77 and 98. The 77 run had one task of about 851 ms from an unknown source. These are local measurements, not taken through CloudFront. Source: [UI-SKY-REVIEW.md](https://github.com/thiujt/AWS-Project/blob/main/air-quality-pipeline/docs/UI-SKY-REVIEW.md).

#### Check on the AWS Console

Region **Asia Pacific (Sydney)**. Screenshots from the team AWS account; the Account ID and contact details are hidden.

1. **CloudFront → Distributions** → the stack distribution → **Origins**: the web bucket with Origin Access Control.

{{< console file="5.5-cloudfront-origin.png" alt="CloudFront Origins · the web-s3 origin uses an S3 bucket with Origin Access Control" >}}

2. **S3** → web bucket → **Permissions**: Block all public access = On; the bucket policy only lets CloudFront read.

{{< console file="5.5-s3-block-public.png" alt="Amazon S3 Permissions · Block all public access is On for the web bucket" >}}

3. **CloudFront → Policies → Response headers**: the policy with `Content-Security-Policy`.

{{< console file="5.5-csp-policy.png" alt="CloudFront Security headers · Content-Security-Policy in aqi-pipeline-security-headers" >}}

#### Web security checks

```bash
curl -sI https://<WebsiteUrl>/ | grep -iE "content-security|strict-transport|x-frame"
curl -s -o /dev/null -w "%{http_code}\n" https://<web-bucket>.s3.ap-southeast-2.amazonaws.com/index.html   # 403
curl -s -o /dev/null -w "%{http_code}\n" https://<WebsiteUrl>/raw/air_quality/                          # 403/404
```

![Direct S3 access returns 403](/images/5-Workshop/access.png)
