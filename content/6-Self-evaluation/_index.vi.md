---
title: "Tự đánh giá"
date: 2026-12-24
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

<!-- BẢN NHÁP: tự chỉnh mức đánh giá và lời nhận xét cho đúng cảm nhận của bạn -->

Trong 12 tuần thực tập tại chương trình **First Cloud AI Journey** của AWS Việt Nam (14/10 – 31/12/2026), tôi đi từ những dịch vụ nền tảng (IAM, VPC, EC2, S3) đến serverless, giám sát và hạ tầng dạng mã. Từ tuần 8, tôi đưa các kiến thức đó vào dự án nhóm **Vietnam Air Quality Pipeline**. Trong dự án, tôi giữ vai trò chủ dự án, phụ trách giao diện dashboard và sửa cơ chế cảnh báo Heartbeat.

| STT | Tiêu chí | Mô tả | Tốt | Khá | Trung bình |
| --- | --- | --- | --- | --- | --- |
| 1 | **Kiến thức và kỹ năng chuyên môn** | Dùng được Lambda, S3, CloudFront, Athena, CloudWatch, SAM trong một hệ thống chạy thật | ✅ | ☐ | ☐ |
| 2 | **Khả năng học hỏi** | Tự tìm hiểu cách CloudWatch đánh giá alarm khi thiếu dữ liệu để sửa lỗi T11 | ✅ | ☐ | ☐ |
| 3 | **Chủ động** | Chủ động đặt quy trình giữ lượt deploy, gom nhánh tích hợp, phát hiện bản web chưa lên production | ✅ | ☐ | ☐ |
| 4 | **Tinh thần trách nhiệm** | Các phase đều có cổng nghiệm thu, tuy phần báo cáo bị dồn về cuối | ☐ | ✅ | ☐ |
| 5 | **Kỷ luật** | Tuân thủ quy tắc dùng chung stack, không đụng production khi chưa tới lượt | ☐ | ✅ | ☐ |
| 6 | **Tính cầu tiến** | Làm lại giao diện nhiều vòng theo góp ý cho đến khi đạt | ✅ | ☐ | ☐ |
| 7 | **Giao tiếp** | Ghi trạng thái dự án rõ ràng, nhưng cần trao đổi sớm hơn khi kế hoạch thay đổi | ☐ | ✅ | ☐ |
| 8 | **Hợp tác nhóm** | Review và merge PR của bạn cùng nhóm, chia việc theo thế mạnh | ✅ | ☐ | ☐ |
| 9 | **Ứng xử chuyên nghiệp** | Tôn trọng phần việc và quyết định chung của nhóm | ✅ | ☐ | ☐ |
| 10 | **Tư duy giải quyết vấn đề** | Tìm ra nguyên nhân alarm báo trễ 4 giờ và kiểm chứng cách sửa | ✅ | ☐ | ☐ |
| 11 | **Đóng góp vào dự án/tổ chức** | Giao diện, giám sát, điều phối và tài liệu Workshop | ✅ | ☐ | ☐ |
| 12 | **Tổng thể** | | ✅ | ☐ | ☐ |

### Cần cải thiện

* **Quản lý thời gian:** nhóm chọn làm xong kỹ thuật rồi mới viết báo cáo, nên báo cáo bị dồn vào những ngày cuối. Lần sau tôi sẽ viết tài liệu song song với từng phase.
* **Kiểm thử sớm hơn:** lỗi Heartbeat chỉ lộ ra khi thử thật trên AWS. Tôi muốn đưa các phép thử "tắt nguồn dữ liệu" vào ngay từ lúc thiết kế alarm.
* **Giao tiếp chủ động:** báo cho cả nhóm ngay khi có thay đổi ảnh hưởng tới người khác, ví dụ việc deploy thiếu phần web.
