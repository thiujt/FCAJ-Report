---
title: "Week 8 Worklog"
date: 2026-12-24
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Week 8 goals

* Settle the topic, approve the design and prepare deployment.
* Bring the team's work onto the main branch and finish the UI.

**Days at the FCAJ office:** 2 Dec (Wed), 4 Dec (Fri) and 8 Dec (Tue).

### Tasks this week

| Day | Task | Start date | Completion date | Reference |
| --- | --- | --- | --- | --- |
| Wed · **Office** | - Team meeting at the office: chose **Air Quality Pipeline**: few services, yet covers ingest, analytics, web and monitoring (Website Health Monitor was too big) | 02/12/2026 | 02/12/2026 | <https://open-meteo.com/en/docs/air-quality-api> |
| Thu | - Finalised Master Plan v2.2: Node.js 22, S3 + CloudFront, no EC2, no API Gateway | 03/12/2026 | 03/12/2026 | [AWS Pricing Calculator](https://calculator.aws/) |
| Fri · **Office** | - Created the team repo `thiujt/AWS-Project`, took over the starter code (PR #1) <br> - First dashboard redesign; first bilingual Workshop draft <br> - Reviewed PR #2, approved Phase 1 and deployment <br> - Set the **deploy-turn** rule | 04/12/2026 | 04/12/2026 | [PROJECT-STATUS.md](https://github.com/thiujt/AWS-Project/blob/74e0e289eb95a450b10724e4b44c9e4d4aeff4c9/air-quality-pipeline/PROJECT-STATUS.md), [PR #1](https://github.com/thiujt/AWS-Project/pull/1), [PR #2](https://github.com/thiujt/AWS-Project/pull/2) |
| Tue · **Office** | - Reviewed and merged PR #3 (robust ingest), #4 (UI), #5 (**34 provinces and cities**) <br> - Added the **Hoàng Sa and Trường Sa archipelagos** to the map <br> - Tried several design directions, settled on **Sky**, addressed 10 review findings <br> - Handed the deploy turn to a teammate | 08/12/2026 | 08/12/2026 | [PR #3](https://github.com/thiujt/AWS-Project/pull/3), [PR #4](https://github.com/thiujt/AWS-Project/pull/4), [PR #5](https://github.com/thiujt/AWS-Project/pull/5) |

### Achievements

* Master Plan v2.2 with a USD 6.21/month estimate; Phase 1 approved; `sam validate` and `sam build` pass.
* The main branch has all 34 provinces and the Sky UI; 49/49 tests pass.
* A deploy-turn process for sharing one AWS stack.
