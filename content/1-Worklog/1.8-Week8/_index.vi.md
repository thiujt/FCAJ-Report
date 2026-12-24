---
title: "Worklog Tuần 8"
date: 2026-12-24
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Mục tiêu tuần 8 (10/12/2026 – 16/12/2026)

* Đưa stack lên AWS và theo dõi những lượt chạy đầu.
* Sửa các lỗi lộ ra khi chạy thật.

### Công việc trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Thứ 2 | - Theo dõi lần deploy đầu: stack `CREATE_COMPLETE`, hai lượt Scheduler đầu ghi đủ 34 điểm, backfill 3.060 phân vùng | 14/12/2026 | 14/12/2026 |  |
| Thứ 3–Thứ 4 | - Phân tích ca T11 không đạt: alarm Heartbeat bật sau khoảng 4 giờ thay vì 2 giờ <br> - Tìm nguyên nhân (CloudWatch lùi về điểm dữ liệu cũ khi thiếu dữ liệu), viết lại rule bằng `FILL(age, 181)` với 9 kỳ 15 phút <br> - Sửa Back/Forward, lỗi cuộn trang, cache 60 giây <br> - Tạo nhánh `integration/phase-7` | 15/12/2026 | 16/12/2026 | [CloudWatch alarm evaluation](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/alarm-evaluation.html) |

### Kết quả đạt được

* Stack `aqi-pipeline` chạy thật tại Sydney, dashboard công khai qua CloudFront.
* Tìm ra nguyên nhân alarm Heartbeat báo trễ 4 giờ và viết lại rule.
* Sửa lỗi Back/Forward và cuộn trang, rút cache HTML/CSS/JS xuống 60 giây.
