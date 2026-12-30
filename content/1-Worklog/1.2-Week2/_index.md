---
title: "Week 2 Worklog"
date: 2026-12-24
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Week 2 goals

* Understand how AWS organises private networks.
* Build a VPC with public and private subnets.

**Days at the FCAJ office:** 22 Oct (Thu) and 27 Oct (Tue).

### Tasks this week

| Day | Task | Start date | Completion date | Reference |
| --- | --- | --- | --- | --- |
| Wed | - VPC, CIDR, subnets, route tables | 21/10/2026 | 21/10/2026 | [How Amazon VPC works](https://docs.aws.amazon.com/vpc/latest/userguide/how-it-works.html) |
| Thu · **Office** | - First day at the FCAJ office: met the mentors and my cohort <br> - **Practice:** a VPC with public/private subnets in 2 AZs and an Internet Gateway; asked a mentor how to split the CIDR | 22/10/2026 | 22/10/2026 | [VPC with public and private subnets](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-example-private-subnets-nat.html) |
| Fri | - **Practice:** added a NAT Gateway for the private subnet, checked the route tables | 23/10/2026 | 23/10/2026 | [NAT gateways](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html) |
| Mon | - Security Groups and Network ACLs <br> - VPC Flow Logs | 26/10/2026 | 26/10/2026 | [VPC security](https://docs.aws.amazon.com/vpc/latest/userguide/infrastructure-security.html), [Flow Logs](https://docs.aws.amazon.com/vpc/latest/userguide/flow-logs.html) |
| Tue · **Office** | - VPC Peering, VPC endpoints (Gateway endpoint for S3), lab done at the office <br> - Cleaned up the lab | 27/10/2026 | 27/10/2026 | [Gateway endpoints for S3](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html) |

### Achievements

* Built a 2-AZ VPC with public/private subnets, Internet Gateway and NAT Gateway.
* Can tell Security Groups (stateful) from Network ACLs (stateless).
* Learned to delete NAT Gateways and Elastic IPs after a lab to avoid charges.
