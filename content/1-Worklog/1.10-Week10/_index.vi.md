---
title: "Worklog Tuần 10"
date: 2026-12-24
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

**Chủ đề:** Dự án: deploy lên Sydney, phát hiện và sửa lỗi alarm Heartbeat  
**Thời gian:** 13/12/2026 – 19/12/2026

### Mục tiêu tuần 10

* Đưa stack lên AWS, theo dõi những lượt chạy đầu và kiểm thử các ca lỗi trên stack QA.
* Sửa lỗi alarm Heartbeat lộ ra khi kiểm thử và kiểm chứng lại trên AWS.

Tuần này làm dự án online, không lên văn phòng.

### Công việc trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Thứ 2 | - Theo dõi lần deploy đầu: stack `CREATE_COMPLETE`, hai lượt Scheduler 21:05 và 22:05 ghi đủ 34 điểm, backfill 3.060 phân vùng | 14/12/2026 | 14/12/2026 | [sam deploy](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/sam-cli-command-reference-sam-deploy.html), [COST.md](https://github.com/thiujt/AWS-Project/blob/main/air-quality-pipeline/docs/COST.md) |
| Thứ 3 | - Theo dõi kết quả kiểm thử trên stack QA (T03, T13, T18, T20 đạt) <br> - Ca T11 không đạt: tắt lịch lúc 10:49, alarm Heartbeat đến 14:50 mới bật. Bắt đầu tìm nguyên nhân | 15/12/2026 | 15/12/2026 | [CloudWatch alarm evaluation](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/alarm-evaluation.html) |
| Thứ 4 | - Tìm ra nguyên nhân: khi thiếu dữ liệu, CloudWatch lùi về các điểm dữ liệu cũ còn "tốt" <br> - Viết lại rule bằng `FILL(age, 181)` với 9 kỳ 15 phút <br> - Sửa Back/Forward, lỗi cuộn trang, rút cache HTML/CSS/JS xuống 60 giây <br> - Tạo nhánh `integration/phase-7` | 16/12/2026 | 16/12/2026 | [CloudWatch metric math](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/using-metric-math.html) |
| Thứ 5–Thứ 6 | - Review kết quả thử lại T11 trên stack QA và lần áp dụng rule mới lên production (23:13 ngày 17/12) | 17/12/2026 | 18/12/2026 | [CloudWatch alarms](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html), [PHASE-6-7-CHECKLIST.md](https://github.com/thiujt/AWS-Project/blob/main/air-quality-pipeline/docs/PHASE-6-7-CHECKLIST.md) |

### Kết quả đạt được

* Stack `aqi-pipeline` chạy thật tại Sydney, dashboard công khai qua CloudFront; backfill đủ 3.060 phân vùng.
* Ca T11 lộ lỗi alarm Heartbeat bật trễ khoảng 4 giờ; sau khi sửa, T11 đạt (2 giờ 15 phút 17 giây).
* Rule mới chạy trên production từ 17/12.
