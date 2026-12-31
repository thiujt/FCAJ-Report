---
title: "Worklog Tuần 7"
date: 2026-12-24
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

**Chủ đề:** Hạ tầng dạng mã và phân tích dữ liệu  
**Thời gian:** 23/11/2026 – 29/11/2026

### Mục tiêu tuần 7

* Mô tả hạ tầng bằng mã và phân tích dữ liệu trên S3 bằng Athena.

### Các công việc đã làm trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 4 | **CloudFormation và AWS SAM:** stack, change set, `sam build`, `sam deploy`, `sam delete`. | 25/11/2026 | 25/11/2026 | [SAM CLI](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/using-sam-cli.html) |
| 6 | **Glue và Athena:** tạo bảng Athena trên dữ liệu JSON trong S3, tìm hiểu partition. **Dự án:** gặp bạn cùng nhóm, bàn sơ bộ đề tài cuối kỳ. | 27/11/2026 | 27/11/2026 | [Athena partition projection](https://docs.aws.amazon.com/athena/latest/ug/partition-projection.html) |

### Kết quả đạt được tuần 7

* Deploy và xoá ứng dụng Lambda + S3 bằng SAM.
* Chạy truy vấn Athena, hiểu cách tính tiền theo lượng dữ liệu quét.
