---
title: "Worklog Tuần 9"
date: 2026-12-24
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu tuần 9

* Đưa stack lên AWS và theo dõi những lượt chạy đầu.
* Kiểm thử các ca lỗi trên stack QA.

Tuần này làm dự án online, không lên văn phòng.

### Công việc trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Thứ 2 | - Theo dõi lần deploy đầu: stack `CREATE_COMPLETE`, hai lượt Scheduler 21:05 và 22:05 ghi đủ 34 điểm, backfill 3.060 phân vùng | 14/12/2026 | 14/12/2026 | [sam deploy](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/sam-cli-command-reference-sam-deploy.html), [COST.md](https://github.com/thiujt/AWS-Project/blob/main/air-quality-pipeline/docs/COST.md) |
| Thứ 3 | - Theo dõi kết quả kiểm thử trên stack QA (T03, T13, T18, T20 đạt) <br> - Ca T11 không đạt: tắt lịch lúc 10:49, alarm Heartbeat đến 14:50 mới bật. Bắt đầu tìm nguyên nhân | 15/12/2026 | 15/12/2026 | [CloudWatch alarm evaluation](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/alarm-evaluation.html) |

### Kết quả đạt được

* Stack `aqi-pipeline` chạy thật tại Sydney, dashboard công khai qua CloudFront.
* Backfill đủ 3.060 phân vùng.
* Ca T11 lộ lỗi: alarm Heartbeat bật trễ khoảng 4 giờ.
