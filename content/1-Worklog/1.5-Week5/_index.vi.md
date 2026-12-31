---
title: "Worklog Tuần 5"
date: 2026-12-24
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

**Chủ đề:** Cơ sở dữ liệu và serverless: RDS, DynamoDB, Lambda  
**Thời gian:** 08/11/2026 – 14/11/2026

### Mục tiêu tuần 5

* Biết chọn loại cơ sở dữ liệu theo bài toán.
* Viết và chạy hàm Lambda.

**Ngày lên văn phòng FCAJ:** 10/11 (Thứ 3).

### Công việc trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Thứ 2 | - RDS: Multi-AZ, read replica, backup | 09/11/2026 | 09/11/2026 | [RDS Multi-AZ](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.html) |
| Thứ 3 · **Văn phòng** | - **Thực hành tại văn phòng:** RDS MySQL trong subnet private, kết nối từ EC2 | 10/11/2026 | 10/11/2026 | [Connect to a DB instance](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_CommonTasks.Connect.html) |
| Thứ 4 | - **Thực hành:** DynamoDB (partition key, sort key, on-demand) | 11/11/2026 | 11/11/2026 | [DynamoDB core components](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.CoreComponents.html) |
| Thứ 5–Thứ 6 | - Lambda: runtime, handler, timeout, memory, execution role <br> - **Thực hành:** Lambda Node.js 22 ghi tệp vào S3 | 12/11/2026 | 13/11/2026 | [Lambda with Node.js](https://docs.aws.amazon.com/lambda/latest/dg/lambda-nodejs.html) |

### Kết quả đạt được

* Tạo RDS MySQL trong subnet private và một bảng DynamoDB on-demand.
* Lambda Node.js đọc/ghi S3 bằng IAM role, không dùng access key.
* Nhận ra với dữ liệu chỉ ghi thêm, dùng để phân tích, thì S3 + Athena rẻ hơn RDS.
