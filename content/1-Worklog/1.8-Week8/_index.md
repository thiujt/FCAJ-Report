---
title: "Week 8 Worklog"
date: 2026-12-24
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

**Theme:** Project: topic, Master Plan and Phase 1 approval  
**Period:** 29/11/2026 – 05/12/2026

### Week 8 goals

* Choose the final project topic and settle the design.
* Set up the team repo, approve Phase 1 and prepare deployment.

**Days at the FCAJ office:** 2 Dec (Wed), 4 Dec (Fri).

### Tasks this week

| Day | Task | Start date | Completion date | Reference |
| --- | --- | --- | --- | --- |
| Mon | - Online team meeting: proposed project ideas (Website Health Monitor, Air Quality Pipeline…) | 30/11/2026 | 30/11/2026 | [AWS Architecture Center](https://aws.amazon.com/architecture/) |
| Tue | - Explored the Open-Meteo Air Quality API and its CAMS data for Vietnamese provinces | 01/12/2026 | 01/12/2026 | <https://open-meteo.com/en/docs/air-quality-api> |
| Wed · **Office** | - Team meeting at the office: chose **Air Quality Pipeline**: few services, yet covers ingest, analytics, web and monitoring (Website Health Monitor was too big) | 02/12/2026 | 02/12/2026 | [Serverless on AWS](https://aws.amazon.com/serverless/) |
| Thu | - Finalised Master Plan v2.2: Node.js 22, S3 + CloudFront, no EC2, no API Gateway | 03/12/2026 | 03/12/2026 | [AWS Pricing Calculator](https://calculator.aws/) |
| Fri · **Office** | - Created the team repo `thiujt/AWS-Project`, took over the starter code (PR #1) <br> - First dashboard redesign; first bilingual Workshop draft <br> - Reviewed PR #2, approved Phase 1 and deployment <br> - Set the **deploy-turn** rule | 04/12/2026 | 04/12/2026 | [PROJECT-STATUS.md](https://github.com/thiujt/AWS-Project/blob/74e0e289eb95a450b10724e4b44c9e4d4aeff4c9/air-quality-pipeline/PROJECT-STATUS.md), [PR #1](https://github.com/thiujt/AWS-Project/pull/1), [PR #2](https://github.com/thiujt/AWS-Project/pull/2) |

### Achievements

* Master Plan v2.2 with a USD 6.21/month estimate.
* Phase 1 approved; `sam validate` and `sam build` pass.
* The team repo has a deploy-turn process for sharing one AWS stack.
