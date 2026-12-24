---
title: "Worklog Tuần 7"
date: 2026-12-24
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu tuần 7 (03/12/2026 – 09/12/2026)

* Duyệt thiết kế và chuẩn bị deploy.
* Gom các phần việc của nhóm vào nhánh chính, hoàn thiện giao diện.

### Công việc trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Thứ 6 | - Tạo repo nhóm `thiujt/AWS-Project`, nhận bàn giao mã nguồn (PR #1) <br> - Thiết kế lại dashboard lần 1, viết bản Workshop song ngữ đầu tiên <br> - Review PR #2, duyệt Phase 1, cho phép deploy <br> - Đặt quy tắc **giữ lượt deploy** | 04/12/2026 | 04/12/2026 | `PROJECT-STATUS.md` |
| Thứ 2 | - Review và merge PR #3 (ingest chịu lỗi), #4 (giao diện), #5 (mở rộng lên **34 tỉnh, thành**) <br> - Thêm **quần đảo Hoàng Sa, Trường Sa** lên bản đồ <br> - Thử nhiều hướng thiết kế, chốt giao diện **Sky**, xử lý 10 góp ý review <br> - Chuyển lượt deploy cho bạn cùng nhóm | 07/12/2026 | 07/12/2026 | GitHub PR #3–#5 |

### Kết quả đạt được

* Phase 1 được duyệt; `sam validate` và `sam build` đạt.
* Nhánh chính có đủ 34 tỉnh, thành và giao diện Sky; 49/49 test đạt.
* Nhóm có quy trình giữ lượt khi dùng chung một stack AWS.
