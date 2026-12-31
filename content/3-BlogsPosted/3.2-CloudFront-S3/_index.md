---
title: "Blog 2"
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# Serving a dashboard through Amazon CloudFront from private S3

**Nguyễn Tuấn Hưng** · 26 December 2026 · [Original post in AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2383722225726069/)

### Summary

The post explains how the team served a public dashboard through CloudFront with a private S3 bucket. CloudFront used Origin Access Control to sign origin requests, and the bucket policy granted read access to the project's distribution. The dashboard loaded over HTTPS, while an anonymous request to the S3 object returned HTTP 403.

The article also describes how the team addressed old JavaScript in cache by adjusting Cache-Control and invalidating the updated site paths. Local mobile Lighthouse measurements used the same sample data before and after prioritising AQI and deferring chart loading.

### Published post

![Screenshot of the Facebook post about CloudFront and private S3](/images/3-Blog/facebook-post-02-cloudfront.png)

### References

- [Restrict access to an Amazon S3 origin](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html)
- [Manage CloudFront cache expiration](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Expiration.html)
