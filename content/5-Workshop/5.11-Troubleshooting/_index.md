---
title : "Troubleshooting"
date : 2026-12-24
weight : 11
chapter : false
pre : " <b> 5.11. </b> "
---

#### Incidents the team ran into

| Date | Incident | Cause | Fix |
|---|---|---|---|
| 4 Dec | Two members could run `sam deploy` against the same shared stack | One AWS account, one stack | The **deploy-turn** rule: write your name under "Current turn" in the status document before deploying, release it afterwards |
| 15 Dec | Test T11: schedule stopped at 10:49 but the Heartbeat alarm only fired at 14:50 | With the latest period empty, CloudWatch falls back to older "good" datapoints; `TreatMissingData` only applies once the whole look-back is empty | `FILL(age, 181)` over 9 × 15-minute periods. Retest: fired after 2 h 15 min 17 s. Details on [page 5.7](../5.7-monitoring/) |
| 16 Dec | The Back/Forward fix was released but viewers still saw the bug | Every file was cached for 24 hours and `app.js` has no version in its name | Cut HTML/CSS/JS caching to 60 seconds and invalidate `/assets/*` on each deploy ([page 5.5](../5.5-web-dashboard/)) |
| 21 Dec | At the 7-day milestone the site still served the old UI | The fix sat on a separate branch, not merged or deployed | Merged the branches into `integration/phase-7` and reran the tests. The same day (21 Dec) a teammate updated the JS/CSS in production and checked that the SHA-256 of the files served by CloudFront matched commit `3dfdf47` |
| 21 Dec | Merge conflict in `PHASE-6-7-CHECKLIST.md` | Two people edited the same acceptance document | Kept the text of the member who had just verified on AWS and added a note about the undeployed part |

#### Common problems when rebuilding the workshop

| Symptom | Check | Fix |
|---|---|---|
| Workshop commands fail with syntax errors on Windows | Are you in PowerShell or cmd? | Use **Git Bash** |
| `sam deploy` hits the wrong account or an expired login | `aws sts get-caller-identity --profile fcaj-workshop` | Sign in again with `aws login`; check Region `ap-southeast-2` |
| No alert emails arrive | SNS → Subscriptions | Click the confirmation link in the first email (status must be `Confirmed`) |
| An Athena query is cancelled for scanning too much | Does the SQL filter on `city` and `dt`? | Add partition filters; the 10 MB workgroup cap is deliberate |
| The dashboard shows the "stale data" banner | Is the Scheduler Enabled? Check the latest Lambda log | Fix the error in the log, then trigger one `hourly` run by hand (page 5.4, step 3) |
| The UI change is deployed but the browser shows the old one | The `Cache-Control` header on `app.js` | Rerun `deploy-web.mjs` (it invalidates) and wait about a minute |
| Stack deletion fails because a bucket is not empty | Did a Lambda run write files during deletion? | Use `cleanup.mjs` rather than deleting by hand: it stops the Lambda first, empties the buckets, and on failure empties them again and retries once |

#### Check on the AWS Console

Region **Asia Pacific (Sydney)**. Screenshots from the team AWS account; the Account ID and contact details are hidden.

1. **CloudWatch → Alarms → `aqi-pipeline-heartbeat`**: the configuration after fixing the 15 December incident, using `FILL(age, 181)`, 15-minute periods, 9 of 9.

{{< console file="5.7-heartbeat-details.png" alt="Heartbeat configuration uses FILL(age, 181), a 15-minute period, and an alarm threshold above 180 minutes for nine consecutive data points" >}}

#### Lessons

+ **Test for real instead of trusting configuration.** The alarm bug only showed up when the data source was really switched off and the delay measured.
+ **Check what is running, not just the branch.** Fixed code is not necessarily in production; compare the CloudFront files with the commit after each deploy.
+ **A shared account needs rules.** The deploy-turn rule kept the team from overwriting each other's stack for the whole project.
