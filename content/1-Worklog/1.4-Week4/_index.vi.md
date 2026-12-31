---
title: "Worklog Tuần 4"
date: 2026-12-24
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

**Chủ đề:** Lưu trữ: Amazon S3 và CloudFront  
**Thời gian:** 01/11/2026 – 07/11/2026

### Mục tiêu tuần 4

* Hiểu S3 và các lớp lưu trữ.
* Đưa một website tĩnh lên S3 private qua CloudFront.

Tuần này tự học online, không lên văn phòng.

### Công việc trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Thứ 2 | - Bucket, object, storage class (Standard, IA, Glacier), versioning | 02/11/2026 | 02/11/2026 | [S3 storage classes](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-class-intro.html) |
| Thứ 3 | - Block Public Access, bucket policy, mã hoá SSE-S3/SSE-KMS | 03/11/2026 | 03/11/2026 | [S3 Block Public Access](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html) |
| Thứ 4–Thứ 5 | - **Thực hành:** website tĩnh trên S3 <br> - **Thực hành:** CloudFront + OAC, invalidation, Cache-Control | 04/11/2026 | 05/11/2026 | [CloudFront OAC](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html) |
| Thứ 6 | - Lifecycle rule, S3 Event Notification | 06/11/2026 | 06/11/2026 | [S3 Lifecycle](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html) |

### Kết quả đạt được

* Website tĩnh chạy qua CloudFront với Origin Access Control, bucket không public. Đây là nền cho dashboard của dự án.
* Biết dùng lifecycle rule và chọn lớp lưu trữ theo chi phí.
