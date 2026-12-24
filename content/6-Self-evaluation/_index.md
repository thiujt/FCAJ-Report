---
title: "Self-evaluation"
date: 2026-12-24
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

<!-- DRAFT: adjust the ratings and comments to your own view -->

Over 12 weeks in AWS Vietnam's **First Cloud AI Journey** (14 Oct – 31 Dec 2026), I moved from the foundations (IAM, VPC, EC2, S3) to serverless, monitoring and infrastructure as code. From week 8 I applied them in the team project **Vietnam Air Quality Pipeline**, where I was the project owner, owned the dashboard UI and fixed the Heartbeat alarm.

| No. | Criterion | Description | Good | Fair | Average |
| --- | --- | --- | --- | --- | --- |
| 1 | **Professional knowledge and skills** | Used Lambda, S3, CloudFront, Athena, CloudWatch and SAM in a live system | ✅ | ☐ | ☐ |
| 2 | **Ability to learn** | Studied how CloudWatch evaluates alarms with missing data to fix T11 | ✅ | ☐ | ☐ |
| 3 | **Initiative** | Set the deploy-turn rule, integrated branches, spotted the web build missing in production | ✅ | ☐ | ☐ |
| 4 | **Responsibility** | Every phase had an acceptance gate, though the report work piled up at the end | ☐ | ✅ | ☐ |
| 5 | **Discipline** | Followed the shared-stack rules; never touched production out of turn | ☐ | ✅ | ☐ |
| 6 | **Growth mindset** | Redid the UI over several rounds of feedback until it worked | ✅ | ☐ | ☐ |
| 7 | **Communication** | Kept the project status clear, but should raise plan changes earlier | ☐ | ✅ | ☐ |
| 8 | **Teamwork** | Reviewed and merged teammates' PRs; split work by strengths | ✅ | ☐ | ☐ |
| 9 | **Professional conduct** | Respected teammates' work and team decisions | ✅ | ☐ | ☐ |
| 10 | **Problem solving** | Found why the alarm was 4 hours late and verified the fix | ✅ | ☐ | ☐ |
| 11 | **Contribution** | UI, monitoring, coordination and Workshop documentation | ✅ | ☐ | ☐ |
| 12 | **Overall** | | ✅ | ☐ | ☐ |

### To improve

* **Time management:** we finished the technical build before writing reports, so the reports were squeezed into the last days. Next time I will document alongside each phase.
* **Test earlier:** the Heartbeat bug only showed up in a real AWS test. I want "stop the data source" tests in the alarm design from the start.
* **Proactive communication:** tell the whole team at once about changes that affect others, such as a deployment that left out the web files.
