---
title: "Worklog Tuần 4"
date: 2026-12-24
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Mục tiêu tuần 4 (12/11/2026 – 18/11/2026)

* Viết và chạy hàm Lambda.
* Kích hoạt Lambda theo sự kiện và theo lịch.

### Công việc trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Thứ 5–Thứ 6 | - Lambda: runtime, handler, timeout, memory, execution role <br> - **Thực hành:** Lambda Node.js 22 ghi tệp vào S3 | 12/11/2026 | 13/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| Thứ 2 | - **Thực hành:** API Gateway HTTP API gọi Lambda | 16/11/2026 | 16/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| Thứ 3–Thứ 4 | - EventBridge rule và EventBridge Scheduler (cron, múi giờ) <br> - **Thực hành:** chạy Lambda mỗi giờ, xem log trong CloudWatch | 17/11/2026 | 18/11/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Kết quả đạt được

* Lambda Node.js đọc/ghi S3 bằng IAM role, không dùng access key.
* Lambda chạy mỗi giờ bằng EventBridge Scheduler theo múi giờ Việt Nam.
* Hiểu cách tính tiền theo lần chạy, chọn Arm64 để rẻ hơn.
