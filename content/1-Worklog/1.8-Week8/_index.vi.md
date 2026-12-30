---
title: "Worklog Tuần 8"
date: 2026-12-24
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Mục tiêu tuần 8

* Chốt đề tài, duyệt thiết kế và chuẩn bị deploy.
* Gom phần việc của nhóm vào nhánh chính, hoàn thiện giao diện.

**Ngày lên văn phòng FCAJ:** 02/12 (Thứ 4), 04/12 (Thứ 6) và 08/12 (Thứ 3).

### Công việc trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Thứ 4 · **Văn phòng** | - Họp nhóm tại văn phòng, chọn **Air Quality Pipeline** vì ít dịch vụ mà vẫn đủ ingest, phân tích, web và giám sát (bản Website Health Monitor quá lớn) | 02/12/2026 | 02/12/2026 | <https://open-meteo.com/en/docs/air-quality-api> |
| Thứ 5 | - Chốt Master Plan v2.2: Node.js 22, S3 + CloudFront, không EC2, không API Gateway | 03/12/2026 | 03/12/2026 | [AWS Pricing Calculator](https://calculator.aws/) |
| Thứ 6 · **Văn phòng** | - Tạo repo nhóm `thiujt/AWS-Project`, nhận bàn giao mã nguồn (PR #1) <br> - Thiết kế lại dashboard lần 1, viết bản Workshop song ngữ đầu tiên <br> - Review PR #2, duyệt Phase 1, cho phép deploy <br> - Đặt quy tắc **giữ lượt deploy** | 04/12/2026 | 04/12/2026 | [PROJECT-STATUS.md](https://github.com/thiujt/AWS-Project/blob/74e0e289eb95a450b10724e4b44c9e4d4aeff4c9/air-quality-pipeline/PROJECT-STATUS.md), [PR #1](https://github.com/thiujt/AWS-Project/pull/1), [PR #2](https://github.com/thiujt/AWS-Project/pull/2) |
| Thứ 3 · **Văn phòng** | - Review và merge PR #3 (ingest chịu lỗi), #4 (giao diện), #5 (mở rộng lên **34 tỉnh, thành**) <br> - Thêm **quần đảo Hoàng Sa, Trường Sa** lên bản đồ <br> - Thử nhiều hướng thiết kế, chốt giao diện **Sky**, xử lý 10 góp ý review <br> - Chuyển lượt deploy cho bạn cùng nhóm | 08/12/2026 | 08/12/2026 | [PR #3](https://github.com/thiujt/AWS-Project/pull/3), [PR #4](https://github.com/thiujt/AWS-Project/pull/4), [PR #5](https://github.com/thiujt/AWS-Project/pull/5) |

### Kết quả đạt được

* Có Master Plan v2.2 với dự toán 6,21 USD/tháng. Phase 1 được duyệt; `sam validate` và `sam build` đạt.
* Nhánh chính có đủ 34 tỉnh, thành và giao diện Sky; 49/49 test đạt.
* Nhóm có quy trình giữ lượt khi dùng chung một stack AWS.
