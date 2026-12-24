---
title: "Self-evaluation"
date: 2026-12-24
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

<!-- DRAFT: adjust the ratings and comments to your own view -->

Over 12 weeks in AWS Vietnam's **First Cloud AI Journey** (14 Oct – 31 Dec 2026), I moved from the foundations (IAM, VPC, EC2, S3) to serverless, monitoring and infrastructure as code. From week 8 I applied them in the team project **Vietnam Air Quality Pipeline**, where I was the project owner, owned the dashboard UI and fixed the Heartbeat alarm.

| No. | Criterion | Good | Fair | Average | Comment |
| --- | --- | --- | --- | --- | --- |
| 1 | **Professional knowledge** | ✅ | ☐ | ☐ | Used Lambda, S3, CloudFront, Athena, CloudWatch and SAM in a system running 24/7. Networking (VPC) is weaker since the project did not need it |
| 2 | **Self-learning and research** | ✅ | ☐ | ☐ | Read up on how CloudWatch evaluates alarms with missing data to find the cause of the T11 failure |
| 3 | **Initiative at work** | ✅ | ☐ | ☐ | Set the deploy-turn rule, merged branches into the integration branch, spotted the web build missing in production |
| 4 | **Discipline and compliance** | ☐ | ✅ | ☐ | Followed the shared-stack rules and never touched production out of turn; the report work piled up at the end |
| 5 | **Communication** | ☐ | ✅ | ☐ | Kept the project status clear, but should tell the team earlier when plans change |
| 6 | **Teamwork** | ✅ | ☐ | ☐ | Reviewed and merged teammates' PRs; split work by each person's strengths |
| 7 | **Problem solving** | ✅ | ☐ | ☐ | Found why the Heartbeat alarm was 4 hours late, proposed the fix and verified it on AWS |
| 8 | **Contribution to the Workshop** | ✅ | ☐ | ☐ | Designed the dashboard UI, fixed the monitoring alarm, coordinated the team, wrote the bilingual Workshop |

### To improve

* **Time management:** we finished the technical build before writing reports, so the reports were squeezed into the last days. Next time I will document alongside each phase.
* **Test earlier:** the Heartbeat bug only showed up in a real AWS test. I want "stop the data source" tests in the alarm design from the start.
* **Proactive communication:** tell the whole team at once about changes that affect others, such as a deployment that left out the web files.
