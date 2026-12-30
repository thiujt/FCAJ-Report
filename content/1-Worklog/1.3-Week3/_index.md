---
title: "Week 3 Worklog"
date: 2026-12-24
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Week 3 goals

* Learn the building blocks of EC2.
* Run a web server on EC2 and know when EC2 is the wrong choice.

Online self-study this week; no office day.

### Tasks this week

| Day | Task | Start date | Completion date | Reference |
| --- | --- | --- | --- | --- |
| Wed | - Instance types, AMIs, EBS, key pairs | 28/10/2026 | 28/10/2026 | [EC2 instance types](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-types.html) |
| Thu–Fri | - **Practice:** launched EC2, SSH, attached an EBS volume, Elastic IP <br> - Connected with Systems Manager Session Manager instead of opening port 22 | 29/10/2026 | 30/10/2026 | [Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html) |
| Mon | - User data web server; created an AMI from the instance | 02/11/2026 | 02/11/2026 | [EC2 user data](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/user-data.html) |
| Tue | - Auto Scaling Groups and Application Load Balancers <br> - Cleaned up the lab | 03/11/2026 | 03/11/2026 | [Auto Scaling + ELB](https://docs.aws.amazon.com/autoscaling/ec2/userguide/autoscaling-load-balancer.html) |

### Achievements

* Launched EC2 and connected with SSH and Session Manager.
* Used user data to install a web server automatically.
* Understood the 24/7 cost of EC2, later the reason the project avoids it.
