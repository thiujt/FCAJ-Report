---
title: "Blog 1"
date: 2026-12-25
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# My "pipeline stopped" alarm fired 4 hours late, and how `FILL()` fixed it in CloudWatch

**Post link:** [FILL IN the AWS Study Group post link] · **Published:** [FILL IN] · **Author:** Nguyen Tuan Hung

### Summary

The post (in Vietnamese) tells the story of the Heartbeat alarm bug in our final project: the schedule stopped at 10:49 but the alarm only fired at 14:50. It explains why `TreatMissingData: breaching` is not enough and how metric math `FILL()` with 15-minute periods makes the alarm fire on time, after about 2 h 15 min.

### Key points

- Why a "pipeline stopped" alarm is harder than others: a stopped system sends no metrics.
- Testing for real by disabling the schedule, not only with `set-alarm-state`.
- Root cause: with missing data, CloudWatch falls back to older "good" datapoints.
- The fix: `FILL(age, 181)`, 15-minute periods, 9 of 9 periods. Retest result: 2 h 15 min 17 s.
- Lessons for designing alarms around missing data.

### Illustration

![Heartbeat alarm before and after the fix](/images/3-Blog/blog1-diagram.png)

### Screenshot of the post

<!-- Put the image at static/images/3-Blog/blog1.png, then uncomment the line below -->
<!-- ![Post on AWS Study Group](/images/3-Blog/blog1.png) -->

### References

- [Amazon CloudWatch: how alarms treat missing data](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html#alarms-and-missing-data)
- [Metric math](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/using-metric-math.html)
- Workshop chapter 5.7 of this report
