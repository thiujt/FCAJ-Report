---
title: "Blog 3"
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# Querying 90 days of data in Athena with a 10 MiB per-query limit

**Nguyen Tuan Hung** · 26 December 2026 · [Original post in AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2383723925725899/)

### Summary

The historical dataset covers 34 locations and uses the S3 partition keys `city` and `dt`. Partition projection in the AWS Glue table lets Athena determine data paths by location and date.

For analyses that returned separate results by location, the team kept the 90-day range and split the input into four groups of eight locations and one group of two. The largest run scanned 5,738,674 bytes, below the workgroup's 10 MiB limit. Total data scanned still includes all five runs.

### Illustration

![34 locations in S3 split into five groups for Athena queries with a 10 MiB per-query limit](/images/3-Blog/blog3-athena.png)

### Published post

![Screenshot of the Facebook post about querying 90 days of data with Amazon Athena](/images/3-Blog/facebook-post-03-athena.png)

### References

- [Use partition projection with Amazon Athena](https://docs.aws.amazon.com/athena/latest/ug/partition-projection.html)
- [Configure per-query data usage controls](https://docs.aws.amazon.com/athena/latest/ug/workgroups-setting-control-limits-cloudwatch.html)
