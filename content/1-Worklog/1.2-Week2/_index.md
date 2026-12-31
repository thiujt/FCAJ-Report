---
title: "Week 2 Worklog"
date: 2026-12-24
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

**Theme:** Networking on AWS: Amazon VPC  
**Period:** 18/10/2026 – 24/10/2026

### Week 2 goals

* Understand how AWS organises private networks.
* Build a VPC with public and private subnets.

**Days at the FCAJ office:** 22 Oct (Thu).

### Tasks this week

| Day | Task | Start date | Completion date | Reference |
| --- | --- | --- | --- | --- |
| Mon | - VPC, CIDR, subnets, route tables | 19/10/2026 | 19/10/2026 | [How Amazon VPC works](https://docs.aws.amazon.com/vpc/latest/userguide/how-it-works.html) |
| Tue | - **Practice:** a VPC with public/private subnets in 2 AZs and an Internet Gateway | 20/10/2026 | 20/10/2026 | [VPC with public and private subnets](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-example-private-subnets-nat.html) |
| Wed | - **Practice:** added a NAT Gateway for the private subnet, checked the route tables | 21/10/2026 | 21/10/2026 | [NAT gateways](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html) |
| Thu · **Office** | - First day at the FCAJ office, met my cohort <br> - Security Groups and Network ACLs, VPC Flow Logs | 22/10/2026 | 22/10/2026 | [VPC security](https://docs.aws.amazon.com/vpc/latest/userguide/infrastructure-security.html), [Flow Logs](https://docs.aws.amazon.com/vpc/latest/userguide/flow-logs.html) |
| Fri | - VPC Peering, VPC endpoints (Gateway endpoint for S3) <br> - Cleaned up the lab | 23/10/2026 | 23/10/2026 | [Gateway endpoints for S3](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html) |

### Achievements

* Built a 2-AZ VPC with public/private subnets, Internet Gateway and NAT Gateway.
* Can tell Security Groups (stateful) from Network ACLs (stateless).
* Learned to delete NAT Gateways and Elastic IPs after a lab to avoid charges.
