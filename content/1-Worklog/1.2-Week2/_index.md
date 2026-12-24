---
title: "Week 2 Worklog"
date: 2026-12-24
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Week 2 goals (29/10/2026 – 04/11/2026)

* Understand how AWS organises private networks.
* Run a server on EC2 and know when EC2 is the wrong choice.

### Tasks this week

| Day | Task | Start date | Completion date | Reference |
| --- | --- | --- | --- | --- |
| Thu–Fri | - VPC, CIDR, subnets, route tables <br> - **Practice:** a VPC with public/private subnets in 2 AZs, Internet Gateway, NAT Gateway | 29/10/2026 | 30/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| Mon | - Security Groups vs Network ACLs, S3 Gateway endpoint | 02/11/2026 | 02/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| Tue–Wed | - EC2: instance types, AMIs, EBS, Elastic IP <br> - **Practice:** launched EC2, connected with Session Manager, user data web server <br> - Removed the NAT Gateway, EC2 and Elastic IP after the lab | 03/11/2026 | 04/11/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Achievements

* Built a 2-AZ VPC with public/private subnets, Internet Gateway and NAT Gateway.
* Launched EC2, connected through Session Manager, installed a web server with user data.
* Understood the 24/7 cost of EC2 and NAT Gateways, later the reason the project avoids EC2.
