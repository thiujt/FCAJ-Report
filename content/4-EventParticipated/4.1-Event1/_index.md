---
title: "Cloud Mastery × FCAJ: CloudOps"
date: 2026-12-12
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

# Report on "Cloud Mastery × FCAJ: CloudOps"

| Item | Details |
| --- | --- |
| Event name | Cloud Mastery × FCAJ, CloudOps track |
| Date and time | Saturday morning, 12 December 2026 |
| Location | Floor 26, Bitexco Tower, Ho Chi Minh City |
| Organiser | FPT University with First Cloud AI Journey (FCAJ) |
| Role | Attendee |

### Purpose of the event

This session closed the Cloud Mastery series (the earlier one covered AI in Enterprise). It focused on running cloud systems at enterprise scale: safe software releases, automated operations, multi-account networking and preparing for infrastructure failures.

### Speakers

- **Duy Khanh** (NAB): From Secure Code to Safe Release
- **Phuc Khang** (FCAJ member): Build, Heal, Break: The Journey Toward Autonomous Cloud Operations on AWS
- **Le Luc** (LPC Co., Ltd) and **Duy Khiem** (Styl Solutions): VPC Peering & Transit Gateway: Connecting the Sky
- **Do Hoang Hieu** (LPC Co., Ltd): Collapse or Survive, when an Availability Zone goes down

The MC was Xuan An.

### Key takeaways

- **Shift security left, release without downtime.** Scan for vulnerabilities (for example with Snyk) while writing code instead of at release time. Roll out new features with Rolling, Blue/Green or Canary depending on the risk, with Feature Flags to switch them off quickly.
- **Build, Break, Heal.** When the operations team is overloaded with manual requests, give developers self-service (Backstage, a temporary environment per Pull Request). Then break things on purpose with AWS FIS under control, and build a self-healing loop towards Agentic Ops.
- **VPC Peering or Transit Gateway.** Peering suits a few VPCs connected directly. As accounts multiply, as in a bank, Transit Gateway acts as the hub, combined with an Inspection VPC for traffic control and VPN/Direct Connect for hybrid cloud.
- **When an AZ fails.** Many Multi-AZ designs that are correct on paper still fail because of gray failures: a component is not fully dead, so health checks still pass. The talk covered RTO/RPO/SLO, Static Stability (provision spare capacity in advance rather than scaling during the incident) and ARC Zonal Shift to move traffic away from a failing AZ.
- The session ended with a "defeat the boss together" quiz game on a platform built by the FCAJ team, where the whole room answered questions to bring the boss down.

### Lessons and how they apply to the project

- **You only know monitoring works after you break something.** The Break part matched our team's lesson in chapter 5.7: the Heartbeat alarm looked right in its configuration, but only cutting the real data source showed it alerted four hours late. After this session I see that as a small chaos test, and one worth running early rather than at the end of a project.
- **Static Stability in a small system.** Our dashboard reads a static `dashboard.json` from S3 through CloudFront. If the ingest Lambda fails, the page still opens with the last run's data and a stale-data warning. I first chose this because it was cheap; the Static Stability talk showed me it also keeps the page alive when a back-end part breaks.
- **Safe releases.** The 24-hour cache bug that served viewers an old `app.js` (chapter 5.5) is a small example of an uncontrolled release. If we continued, I would add automated tests before `deploy-web` and a quick way to roll back.
- The multi-account networking part does not apply yet, since the project uses one account and no VPC, but I noted it for larger systems.

### Check-in photo

![Check-in photo, 12 December 2026](/images/4-Event/event1.jpg)

*Me (circled in red) in the audience on the 26th floor of Bitexco.*
