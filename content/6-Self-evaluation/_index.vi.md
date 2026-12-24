---
title: "Tự đánh giá"
date: 2026-12-24
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

<!-- BẢN NHÁP: tự chỉnh mức đánh giá và lời nhận xét cho đúng cảm nhận của bạn -->

Trong 12 tuần thực tập tại chương trình **First Cloud AI Journey** của AWS Việt Nam (14/10 – 31/12/2026), tôi đi từ những dịch vụ nền tảng (IAM, VPC, EC2, S3) đến serverless, giám sát và hạ tầng dạng mã. Từ tuần 8, tôi đưa các kiến thức đó vào dự án nhóm **Vietnam Air Quality Pipeline**. Trong dự án, tôi giữ vai trò chủ dự án, phụ trách giao diện dashboard và sửa cơ chế cảnh báo Heartbeat.

| STT | Tiêu chí | Tốt | Khá | Trung bình | Nhận xét |
| --- | --- | --- | --- | --- | --- |
| 1 | **Kiến thức chuyên môn** | ✅ | ☐ | ☐ | Dùng được Lambda, S3, CloudFront, Athena, CloudWatch và SAM trong một hệ thống chạy thật 24/7. Còn yếu phần mạng (VPC) vì dự án không cần dùng |
| 2 | **Khả năng tự học & nghiên cứu** | ✅ | ☐ | ☐ | Tự đọc tài liệu về cách CloudWatch đánh giá alarm khi thiếu dữ liệu để tìm ra nguyên nhân lỗi T11 |
| 3 | **Tính chủ động trong công việc** | ✅ | ☐ | ☐ | Đặt quy tắc giữ lượt deploy, gom các nhánh vào nhánh tích hợp, phát hiện bản web chưa lên production |
| 4 | **Kỷ luật & tuân thủ quy định** | ☐ | ✅ | ☐ | Tuân thủ quy tắc dùng chung stack, không thao tác lên production khi chưa tới lượt; phần báo cáo bị dồn về cuối kỳ |
| 5 | **Kỹ năng giao tiếp** | ☐ | ✅ | ☐ | Ghi trạng thái dự án rõ ràng, nhưng cần báo cho nhóm sớm hơn khi kế hoạch thay đổi |
| 6 | **Làm việc nhóm (Teamwork)** | ✅ | ☐ | ☐ | Review và merge PR của bạn cùng nhóm, chia việc theo thế mạnh của từng người |
| 7 | **Năng lực giải quyết vấn đề** | ✅ | ☐ | ☐ | Tìm ra vì sao alarm Heartbeat báo trễ 4 giờ, đề xuất cách sửa và kiểm chứng lại trên AWS |
| 8 | **Đóng góp cho Workshop** | ✅ | ☐ | ☐ | Thiết kế giao diện dashboard, sửa alarm giám sát, điều phối nhóm, viết tài liệu Workshop song ngữ |

### Cần cải thiện

* **Quản lý thời gian:** nhóm chọn làm xong kỹ thuật rồi mới viết báo cáo, nên báo cáo bị dồn vào những ngày cuối. Lần sau tôi sẽ viết tài liệu song song với từng phase.
* **Kiểm thử sớm hơn:** lỗi Heartbeat chỉ lộ ra khi thử thật trên AWS. Tôi muốn đưa các phép thử "tắt nguồn dữ liệu" vào ngay từ lúc thiết kế alarm.
* **Giao tiếp chủ động:** báo cho cả nhóm ngay khi có thay đổi ảnh hưởng tới người khác, ví dụ việc deploy thiếu phần web.
