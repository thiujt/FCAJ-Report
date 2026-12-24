---
title: "Worklog Tuần 8"
date: 2026-12-24
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Mục tiêu tuần 8 (02/12/2026 – 08/12/2026)

* Chốt đề tài, duyệt thiết kế và chuẩn bị deploy.
* Gom phần việc của nhóm vào nhánh chính, hoàn thiện giao diện.

### Công việc trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Thứ 4–Thứ 5 | - Chọn **Air Quality Pipeline** vì ít dịch vụ mà vẫn đủ ingest, phân tích, web và giám sát (bản Website Health Monitor quá lớn) <br> - Chốt Master Plan v2.2: Node.js 22, S3 + CloudFront, không EC2, không API Gateway | 02/12/2026 | 03/12/2026 | <https://open-meteo.com/en/docs/air-quality-api> |
| Thứ 6 | - Tạo repo nhóm `thiujt/AWS-Project`, nhận bàn giao mã nguồn (PR #1) <br> - Thiết kế lại dashboard lần 1, viết bản Workshop song ngữ đầu tiên <br> - Review PR #2, duyệt Phase 1, cho phép deploy <br> - Đặt quy tắc **giữ lượt deploy** | 04/12/2026 | 04/12/2026 | `PROJECT-STATUS.md` |
| Thứ 3 | - Review và merge PR #3 (ingest chịu lỗi), #4 (giao diện), #5 (mở rộng lên **34 tỉnh, thành**) <br> - Thêm **quần đảo Hoàng Sa, Trường Sa** lên bản đồ <br> - Thử nhiều hướng thiết kế, chốt giao diện **Sky**, xử lý 10 góp ý review <br> - Chuyển lượt deploy cho bạn cùng nhóm | 08/12/2026 | 08/12/2026 | GitHub PR #3–#5 |

### Kết quả đạt được

* Có Master Plan v2.2 với dự toán 6,21 USD/tháng. Phase 1 được duyệt; `sam validate` và `sam build` đạt.
* Nhánh chính có đủ 34 tỉnh, thành và giao diện Sky; 49/49 test đạt.
* Nhóm có quy trình giữ lượt khi dùng chung một stack AWS.
