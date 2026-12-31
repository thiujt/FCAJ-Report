---
title: "Worklog Tuần 6"
date: 2026-12-24
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

**Chủ đề:** Sự kiện và lập lịch: API Gateway, EventBridge, CloudWatch, SNS  
**Thời gian:** 15/11/2026 – 21/11/2026

### Mục tiêu tuần 6

* Kích hoạt Lambda theo sự kiện và theo lịch.
* Theo dõi ứng dụng và nhận cảnh báo khi có sự cố.

Tuần này tự học online, không lên văn phòng.

### Công việc trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Thứ 2 | - **Thực hành:** API Gateway HTTP API gọi Lambda | 16/11/2026 | 16/11/2026 | [API Gateway HTTP APIs](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api.html) |
| Thứ 3–Thứ 4 | - EventBridge rule và EventBridge Scheduler (cron, múi giờ) <br> - **Thực hành:** chạy Lambda mỗi giờ | 17/11/2026 | 18/11/2026 | [EventBridge Scheduler](https://docs.aws.amazon.com/scheduler/latest/UserGuide/schedule-types.html) |
| Thứ 5–Thứ 6 | - CloudWatch Logs, Logs Insights, metric, Embedded Metric Format <br> - **Thực hành:** alarm gửi email qua SNS, thử bằng `set-alarm-state` <br> - CloudTrail | 19/11/2026 | 20/11/2026 | [Embedded Metric Format](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch_Embedded_Metric_Format.html) |

### Kết quả đạt được

* Lambda chạy mỗi giờ bằng EventBridge Scheduler theo múi giờ Việt Nam.
* Tạo metric, alarm, dashboard CloudWatch và nhận email qua SNS.
* Biết Embedded Metric Format, cách ghi metric không cần gọi API.
