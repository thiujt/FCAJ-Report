---
title: "Blog 1"
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# Building a 34-location air quality pipeline on AWS

**Nguyen Tuan Hung** · 26 December 2026 · [Original post in AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2383707742394184/)

### Summary

The Vietnamese post documents the team's deployment of the 26-resource `aqi-pipeline` stack with AWS SAM, post-deployment checks, actual costs compared with the estimate, and verification of QA cleanup.

### Key points

- A USD 10 Budget and short-lived credentials before deploying.
- One-command `sam deploy`: 34 locations per run, 3,060 backfill partitions.
- Verification: SNS, ALARM/OK emails, buckets returning 403, a misbehaving Lambda getting `AccessDenied`; destructive cases on a separate QA stack.
- Cost Explorer recorded USD 0.06514 before credits across the AWS account for 15–21 December UTC. The USD 7.19 estimate covers a 30-day workload and one backfill.
- Verified QA stack cleanup in CloudFormation, which reported `DELETE_COMPLETE`.

### Illustration

![Deploy, verify, cost and cleanup flow](/images/3-Blog/blog1-diagram.png)

### Published post

![Screenshot of the Facebook post about the 34-location air quality pipeline](/images/3-Blog/facebook-post-01-pipeline.png)

### References

- [AWS SAM CLI `sam deploy`](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/sam-cli-command-reference-sam-deploy.html)
- [AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html)
- [AWS Cost Explorer](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html)
