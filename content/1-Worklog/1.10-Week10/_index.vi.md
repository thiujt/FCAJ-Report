---
title: "Worklog Tuần 10"
date: 2026-12-24
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

**Chủ đề:** Dự án: deploy lên Sydney và sửa alarm Heartbeat  
**Thời gian:** 14/12/2026 – 20/12/2026

### Mục tiêu tuần 10

* Đưa stack lên AWS và sửa lỗi lộ ra khi kiểm thử.

### Các công việc đã làm trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 4 | **Deploy:** sau lần deploy đầu (14/12), stack chạy đủ 34 điểm, backfill 3.060 phân vùng. **Sửa lỗi:** ca T11 cho thấy alarm Heartbeat bật trễ khoảng 4 giờ; tìm ra nguyên nhân và viết lại rule bằng `FILL(age, 181)`. | 16/12/2026 | 16/12/2026 | [CloudWatch metric math](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/using-metric-math.html) |

### Kết quả đạt được tuần 10

* Stack chạy thật tại Sydney, dashboard công khai qua CloudFront.
* T11 đạt sau khi sửa (2 giờ 15 phút 17 giây); rule mới chạy trên production từ 17/12.
