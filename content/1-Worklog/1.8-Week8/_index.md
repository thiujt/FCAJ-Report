---
title: "Week 8 Worklog"
date: 2026-12-24
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Week 8 goals (02/12/2026 – 08/12/2026)

* Settle the topic, approve the design and prepare deployment.
* Bring the team's work onto the main branch and finish the UI.

### Tasks this week

| Day | Task | Start date | Completion date | Reference |
| --- | --- | --- | --- | --- |
| Wed–Thu | - Chose **Air Quality Pipeline**: few services, yet covers ingest, analytics, web and monitoring (Website Health Monitor was too big) <br> - Finalised Master Plan v2.2: Node.js 22, S3 + CloudFront, no EC2, no API Gateway | 02/12/2026 | 03/12/2026 | <https://open-meteo.com/en/docs/air-quality-api> |
| Fri | - Created the team repo `thiujt/AWS-Project`, took over the starter code (PR #1) <br> - First dashboard redesign; first bilingual Workshop draft <br> - Reviewed PR #2, approved Phase 1 and deployment <br> - Set the **deploy-turn** rule | 04/12/2026 | 04/12/2026 | `PROJECT-STATUS.md` |
| Tue | - Reviewed and merged PR #3 (robust ingest), #4 (UI), #5 (**34 provinces and cities**) <br> - Added the **Hoàng Sa and Trường Sa archipelagos** to the map <br> - Tried several design directions, settled on **Sky**, addressed 10 review findings <br> - Handed the deploy turn to a teammate | 08/12/2026 | 08/12/2026 | GitHub PR #3–#5 |

### Achievements

* Master Plan v2.2 with a USD 6.21/month estimate; Phase 1 approved; `sam validate` and `sam build` pass.
* The main branch has all 34 provinces and the Sky UI; 49/49 tests pass.
* A deploy-turn process for sharing one AWS stack.
