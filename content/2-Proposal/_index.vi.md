---
title: "Bản đề xuất"
date: 2026-12-24
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# Vietnam Air Quality Pipeline
## Hệ thống serverless thu thập, phân tích và công bố chất lượng không khí cho 34 tỉnh, thành

### 1. Tóm tắt

Dự án xây dựng một hệ thống tự động trên AWS. Mỗi giờ hệ thống lấy chỉ số chất lượng không khí của 34 điểm đại diện cho 34 tỉnh, thành Việt Nam, lưu lịch sử vào data lake trên Amazon S3, cho phép phân tích bằng SQL với Amazon Athena và công bố một dashboard song ngữ qua Amazon CloudFront. Hệ thống không dùng máy chủ. Toàn bộ hạ tầng được mô tả bằng AWS SAM nên có thể dựng lại hoặc xoá sạch bằng một lệnh. Chi phí dự kiến dưới 10 USD/tháng.

### 2. Vấn đề

*Hiện trạng*

Mùa đông, PM2.5 ở Hà Nội và nhiều tỉnh phía Bắc thường vượt mức khuyến cáo của WHO. Người dùng muốn biết nhanh "hôm nay ra đường có ổn không". Họ cũng cần biết giờ nào trong ngày bụi mịn thường cao. Số liệu hiện nằm rải rác trong nhiều ứng dụng, ít khi cho xem lại lịch sử và hầu như không cho tự truy vấn.

*Giải pháp đề xuất*

Thu thập dữ liệu mô hình CAMS qua Open-Meteo Air Quality API (miễn phí, không cần API key), lưu nguyên bản theo từng điểm và từng ngày. Từ đó tạo một tệp JSON tổng hợp cho dashboard tĩnh. Người vận hành nhận email khi AQI vượt ngưỡng hoặc khi pipeline ngừng chạy.

*Giới hạn cần nói rõ*

Đây là dữ liệu mô hình khí quyển, không phải số đo tại trạm mặt đất. Dashboard ghi rõ điều này và không đưa ra lời khuyên y tế.

### 3. Kiến trúc giải pháp

![Kiến trúc đề xuất](/images/2-Proposal/architecture.png)

| Thành phần | Dịch vụ AWS | Lý do chọn |
|---|---|---|
| Lập lịch | Amazon EventBridge Scheduler | Cron theo múi giờ `Asia/Ho_Chi_Minh`, không cần máy chủ |
| Xử lý | AWS Lambda (Node.js 22, Arm64) | Mỗi giờ chỉ chạy vài giây, trả tiền theo lần chạy |
| Lưu trữ | Amazon S3 (2 bucket) | Tách dữ liệu thô với website để phân quyền chặt hơn |
| Danh mục dữ liệu | AWS Glue Data Catalog | Partition projection, không cần crawler |
| Phân tích | Amazon Athena | SQL trực tiếp trên S3, giới hạn 10 MB mỗi truy vấn |
| Phân phối web | Amazon CloudFront + OAC | Bucket web vẫn private, chỉ phục vụ HTTPS |
| Giám sát | Amazon CloudWatch + SNS | Logs, metric EMF, alarm và email |
| Hạ tầng dạng mã | AWS SAM / CloudFormation | Dựng lại và dọn dẹp lặp lại được |

**Không dùng:** EC2 (lãng phí khi chỉ chạy vài giây mỗi giờ), API Gateway (dashboard chỉ cần một tệp JSON tĩnh), RDS/DynamoDB (Athena trên S3 đủ cho nhu cầu phân tích), Glacier (dữ liệu quá nhỏ, phí truy xuất lớn hơn tiền tiết kiệm được).

### 4. Kế hoạch triển khai

| Giai đoạn | Nội dung | Cổng nghiệm thu |
|---|---|---|
| Phase 0–1 | Chọn đề tài, Budget, thiết kế dữ liệu, sơ đồ, test tại máy | Chủ dự án duyệt thiết kế |
| Phase 2 | Lambda ingest, Scheduler, S3, IAM | Hai lượt chạy liên tiếp ghi đủ dữ liệu |
| Phase 3–5 | Backfill 90 ngày, Athena, CloudWatch, SNS | 7 truy vấn chạy được, alarm gửi email |
| Phase 6 | Dashboard S3 + CloudFront | Chạy được trên mobile 375 px và desktop |
| Phase 7 | Kiểm thử T01–T20, chạy liên tục 7 ngày, đối chiếu chi phí | Không lỗi nghiêm trọng, chi phí trong Budget |
| Phase 8 | Workshop, video demo, dọn dẹp | Xoá sạch tài nguyên, kiểm tra Billing |

Nhóm làm theo **lượt**: tại một thời điểm chỉ một thành viên được thao tác lên stack dùng chung. Người đang giữ lượt được ghi trong tài liệu trạng thái dự án.

### 5. Ngân sách dự kiến

Ước tính bằng AWS Pricing Calculator cho 30 ngày tại Region Sydney (`ap-southeast-2`), chưa tính credits và Free Tier:

| Phạm vi | Ước tính |
|---|---:|
| Thiết kế ban đầu, 5 thành phố | ≈ 6,21 USD/tháng |
| Mở rộng 34 điểm, kèm một lần backfill 90 ngày | ≈ 7,19 USD/tháng |

Khoảng 96% chi phí đến từ CloudWatch (dashboard 3 USD và custom metric). Lambda, S3 và Athena cộng lại chưa tới 0,10 USD. AWS Budget đặt ở mức 10 USD/tháng, cảnh báo ở 5 USD và 10 USD.

### 6. Rủi ro và cách giảm thiểu

| Rủi ro | Ảnh hưởng | Cách giảm thiểu |
|---|---|---|
| Open-Meteo lỗi hoặc chậm | Thiếu dữ liệu một giờ | Timeout và thử lại; một điểm lỗi không làm hỏng cả lượt; ghi đè cả ngày nên tự lấp chỗ thiếu |
| Pipeline ngừng mà không ai biết | Dashboard hiện số cũ | Alarm Heartbeat coi "thiếu dữ liệu" là lỗi; web đánh dấu dữ liệu cũ |
| Chi phí vượt dự kiến | Mất credits | Budget, giới hạn quét Athena, log giữ 14 ngày |
| Lộ dữ liệu hoặc khoá truy cập | Rủi ro bảo mật | Bucket private, OAC, IAM quyền tối thiểu, không commit khoá |
| Nhiều người cùng deploy | Ghi đè stack của nhau | Quy tắc giữ lượt deploy |

### 7. Kết quả mong đợi

- Dashboard công khai cập nhật mỗi giờ cho 34 tỉnh, thành, song ngữ Việt/Anh, dùng tốt trên điện thoại.
- Kho dữ liệu lịch sử truy vấn được bằng SQL, ví dụ giờ cao điểm PM2.5 hay số ngày vượt khuyến cáo WHO.
- Cảnh báo email khi AQI cao hoặc khi pipeline ngừng.
- Một Workshop song ngữ cho người khác làm lại từ đầu và dọn dẹp sạch sau khi xong.
