---
title: "Các bài blog đã đăng"
date: 2026-12-24
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

<!-- TODO: thay bằng link bài đã đăng thật trên AWS Study Group; chốt phân công với nhóm vì blog là phần dùng chung -->

Ba bài blog nhóm viết từ kinh nghiệm làm dự án Vietnam Air Quality Pipeline:

### [Blog 1 - Xây dựng data pipeline serverless với Lambda, S3 và Athena](3.1-Blog1/)
Cách lập lịch Lambda mỗi giờ, lưu dữ liệu thô theo phân vùng `city`/`dt` trên S3 và truy vấn bằng Athena với partition projection, không cần crawler.

### [Blog 2 - Host dashboard tĩnh an toàn với S3, CloudFront và OAC](3.2-Blog2/)
Giữ bucket private, phục vụ qua CloudFront Origin Access Control, gắn Content Security Policy chặt và tính trước chuyện cache khi cập nhật giao diện.

### [Blog 3 - Giám sát pipeline bằng CloudWatch Embedded Metric Format và alarm](3.3-Blog3/)
Ghi metric bằng EMF và bài học khi alarm Heartbeat báo trễ 4 giờ: dùng `FILL()` để xử lý kỳ thiếu dữ liệu.
