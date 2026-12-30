---
title: "Blog 1"
date: 2026-12-25
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# Alarm "pipeline ngừng chạy" báo trễ 4 giờ và cách sửa bằng `FILL()` trong CloudWatch

**Link bài viết:** [ĐIỀN link bài đăng trên AWS Study Group] · **Ngày đăng:** [ĐIỀN] · **Tác giả:** Nguyễn Tuấn Hùng

### Tóm tắt

Bài viết kể lại lỗi alarm Heartbeat trong dự án cuối kỳ của nhóm: lịch chạy dừng lúc 10:49 nhưng alarm đến 14:50 mới báo. Bài giải thích vì sao `TreatMissingData: breaching` chưa đủ, và cách dùng metric math `FILL()` với kỳ 15 phút để alarm báo đúng sau khoảng 2 giờ 15 phút.

### Nội dung chính

- Vì sao alarm phát hiện "pipeline ngừng chạy" khó hơn các alarm khác: không có metric khi hệ thống ngừng.
- Thử thật bằng cách tắt lịch chạy, không chỉ dùng `set-alarm-state`.
- Nguyên nhân: khi thiếu dữ liệu, CloudWatch lùi về các điểm dữ liệu cũ còn "tốt".
- Cách sửa: `FILL(age, 181)`, kỳ 15 phút, 9/9 kỳ. Kết quả thử lại: 2 giờ 15 phút 17 giây.
- Bài học khi thiết kế alarm cho dữ liệu bị thiếu.

### Hình ảnh minh họa

![Alarm Heartbeat trước và sau khi sửa](/images/3-Blog/blog1-diagram.png)

### Ảnh chụp bài đăng

<!-- Đặt ảnh vào static/images/3-Blog/blog1.png rồi bỏ dấu chú thích dòng dưới -->
<!-- ![Bài đăng trên AWS Study Group](/images/3-Blog/blog1.png) -->

### Tài liệu tham khảo

- [Amazon CloudWatch: xử lý dữ liệu bị thiếu](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html#alarms-and-missing-data)
- [Metric math](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/using-metric-math.html)
- Workshop trang 5.7 của báo cáo này
