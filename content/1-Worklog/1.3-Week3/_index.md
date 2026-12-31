---
title: "Week 3 Worklog"
date: 2026-12-24
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

**Theme:** Virtual servers: Amazon EC2  
**Period:** 25/10/2026 – 31/10/2026

### Week 3 goals

* Learn the building blocks of EC2.
* Run a web server on EC2 and know when EC2 is the wrong choice.

**Days at the FCAJ office:** 27 Oct (Tue).

### Tasks this week

| Day | Task | Start date | Completion date | Reference |
| --- | --- | --- | --- | --- |
| Mon | - Instance types, AMIs, EBS, key pairs | 26/10/2026 | 26/10/2026 | [EC2 instance types](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-types.html) |
| Tue · **Office** | - **Practice at the office:** launched EC2, SSH, attached an EBS volume, Elastic IP | 27/10/2026 | 27/10/2026 | [Launch an instance](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EC2_GetStarted.html) |
| Wed | - Connected with Systems Manager Session Manager instead of opening port 22 <br> - User data web server; created an AMI from the instance | 28/10/2026 | 28/10/2026 | [Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html), [EC2 user data](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/user-data.html) |
| Thu–Fri | - Auto Scaling Groups and Application Load Balancers <br> - Cleaned up the lab | 29/10/2026 | 30/10/2026 | [Auto Scaling + ELB](https://docs.aws.amazon.com/autoscaling/ec2/userguide/autoscaling-load-balancer.html) |

### Achievements

* Launched EC2 and connected with SSH and Session Manager.
* Used user data to install a web server automatically.
* Understood the 24/7 cost of EC2, later the reason the project avoids it.
