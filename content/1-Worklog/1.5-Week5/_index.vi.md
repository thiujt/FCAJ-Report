---
title: "Worklog Tuần 5"
date: 2026-12-24
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Mục tiêu tuần 5

* Biết chọn loại cơ sở dữ liệu theo bài toán.
* Viết và chạy hàm Lambda.

Tuần này tự học online, không lên văn phòng.

### Công việc trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Thứ 4–Thứ 5 | - RDS: Multi-AZ, read replica, backup <br> - **Thực hành:** RDS MySQL trong subnet private, kết nối từ EC2 | 11/11/2026 | 12/11/2026 | [RDS Multi-AZ](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.html) |
| Thứ 6 | - **Thực hành:** DynamoDB (partition key, sort key, on-demand) | 13/11/2026 | 13/11/2026 | [DynamoDB core components](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.CoreComponents.html) |
| Thứ 2–Thứ 3 | - Lambda: runtime, handler, timeout, memory, execution role <br> - **Thực hành:** Lambda Node.js 22 ghi tệp vào S3 | 16/11/2026 | 17/11/2026 | [Lambda with Node.js](https://docs.aws.amazon.com/lambda/latest/dg/lambda-nodejs.html) |

### Kết quả đạt được

* Tạo RDS MySQL trong subnet private và một bảng DynamoDB on-demand.
* Lambda Node.js đọc/ghi S3 bằng IAM role, không dùng access key.
* Nhận ra với dữ liệu chỉ ghi thêm, dùng để phân tích, thì S3 + Athena rẻ hơn RDS.
