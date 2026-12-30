---
title: "Worklog Tuần 10"
date: 2026-12-24
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu tuần 10

* Sửa các lỗi lộ ra khi chạy thật và kiểm chứng lại trên AWS.
* Hoàn thành đợt chạy liên tục 7 ngày và chốt sơ đồ kiến trúc.

Tuần này làm dự án online, không lên văn phòng.

### Công việc trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Thứ 4 | - Tìm ra nguyên nhân: khi thiếu dữ liệu, CloudWatch lùi về các điểm dữ liệu cũ còn "tốt" <br> - Viết lại rule bằng `FILL(age, 181)` với 9 kỳ 15 phút <br> - Sửa Back/Forward, lỗi cuộn trang, rút cache HTML/CSS/JS xuống 60 giây <br> - Tạo nhánh `integration/phase-7` | 16/12/2026 | 16/12/2026 | [CloudWatch metric math](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/using-metric-math.html) |
| Thứ 5–Thứ 6 | - Review kết quả thử lại T11 trên stack QA và lần áp dụng rule mới lên production (23:13 ngày 17/12) | 17/12/2026 | 18/12/2026 | [CloudWatch alarms](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html), [PHASE-6-7-CHECKLIST.md](https://github.com/thiujt/AWS-Project/blob/main/air-quality-pipeline/docs/PHASE-6-7-CHECKLIST.md) |
| Thứ 2 | - Kiểm tra mốc chạy liên tục 7 ngày: site vẫn cập nhật đủ 34 điểm <br> - Phát hiện bản sửa giao diện chưa lên production, gom commit của nhóm <br> - Vẽ lại sơ đồ kiến trúc | 21/12/2026 | 21/12/2026 | <https://aws.amazon.com/architecture/icons/> |

### Kết quả đạt được

* T11 đạt sau khi sửa (2 giờ 15 phút 17 giây). Rule mới chạy trên production.
* Đợt chạy 7 ngày không lỗi.
* Sơ đồ kiến trúc 34 điểm vẽ lại bằng draw.io và AWS Architecture Icons.
