---
title: "Workshop"
date: 2026-12-24
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

# Dashboard chất lượng không khí 34 tỉnh, thành trên AWS Serverless

Workshop hướng dẫn dựng lại hệ thống của nhóm nice, từ một kho mã nguồn trống đến một trang web công khai cập nhật mỗi giờ, rồi dọn sạch toàn bộ tài nguyên. Hệ thống chạy thật tại Region Sydney (`ap-southeast-2`) từ ngày 14/12/2026. Mọi con số trong workshop đều lấy từ lần chạy đó.

Workshop đi theo thứ tự dữ liệu chảy qua hệ thống: **lấy về → lưu lại → hiển thị → phân tích → giám sát**. Trang 5.5 (dashboard) và 5.7 (alarm Heartbeat) là hai phần tôi trực tiếp thiết kế và sửa, nên được viết chi tiết hơn.

{{% notice info %}}
**Live demo:** [https://d24mmvmp0on6hb.cloudfront.net/](https://d24mmvmp0on6hb.cloudfront.net/) (chạy đến hết 31/12/2026) · **Mã nguồn:** [github.com/thiujt/AWS-Project](https://github.com/thiujt/AWS-Project)
{{% /notice %}}

#### Bạn sẽ làm được gì

+ Chạy một hàm Lambda theo lịch mỗi giờ bằng EventBridge Scheduler.
+ Lưu dữ liệu vào S3 theo phân vùng `city`/`dt` và truy vấn bằng Athena mà không cần crawler.
+ Đưa một website tĩnh lên S3 private và phục vụ qua CloudFront với Origin Access Control.
+ Thiết kế một dashboard chỉ đọc một tệp JSON, chạy tốt trên điện thoại và tuân thủ Content Security Policy chặt.
+ Ghi metric bằng Embedded Metric Format, đặt alarm phát hiện pipeline ngừng chạy và nhận email qua SNS.
+ Ước tính chi phí, đối chiếu với hoá đơn thật và xoá sạch tài nguyên.

#### Nội dung

1. [Tổng quan và kiến trúc](5.1-Overview/)
2. [Chuẩn bị môi trường](5.2-Prerequisite/)
3. [Triển khai hạ tầng bằng AWS SAM](5.3-Deploy-stack/)
4. [Thu thập và nạp dữ liệu lịch sử](5.4-Ingest-and-backfill/)
5. [Dashboard công khai qua CloudFront](5.5-Web-dashboard/)
6. [Phân tích bằng Athena](5.6-Athena/)
7. [Giám sát và bài học từ alarm Heartbeat](5.7-Monitoring/)
8. [Kiểm thử, chi phí và bảo mật](5.8-Testing-cost-security/)
9. [Dọn dẹp và kết luận](5.9-Cleanup/)
10. [Demo](5.10-Demo/)
11. [Sự cố và cách xử lý](5.11-Troubleshooting/)

**Chi phí (COST):** dự toán ≈ 7,19 USD cho 30 ngày; Cost Explorer đo được 0,06514 USD cho 7 ngày đầu, trước credits. Chi tiết ở [trang 5.8](5.8-Testing-cost-security/).
