---
title: "Worklog Tuần 3"
date: 2026-12-24
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Mục tiêu tuần 3 (05/11/2026 – 11/11/2026)

* Đưa một website tĩnh lên S3 private qua CloudFront.
* Biết chọn loại cơ sở dữ liệu theo bài toán.

### Công việc trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Thứ 5 | - S3: bucket, storage class, versioning, lifecycle, Block Public Access, mã hoá SSE-S3 | 05/11/2026 | 05/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| Thứ 6–Thứ 2 | - **Thực hành:** website tĩnh trên S3, phục vụ qua CloudFront + OAC <br> - Cache-Control và CloudFront invalidation | 06/11/2026 | 09/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| Thứ 3 | - **Thực hành:** RDS MySQL trong subnet private, kết nối từ EC2 | 10/11/2026 | 10/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| Thứ 4 | - **Thực hành:** DynamoDB (partition key, sort key, on-demand) <br> - So sánh chi phí các lựa chọn, dọn tài nguyên lab | 11/11/2026 | 11/11/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Kết quả đạt được

* Website tĩnh chạy qua CloudFront với Origin Access Control, bucket không public. Đây là nền cho dashboard của dự án.
* Tạo RDS MySQL trong subnet private và một bảng DynamoDB on-demand.
* Nhận ra với dữ liệu chỉ ghi thêm, dùng để phân tích, thì S3 + Athena rẻ hơn RDS.
