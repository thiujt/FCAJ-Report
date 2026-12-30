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

### 3. Mục tiêu và phạm vi

*Mục tiêu đo được*

| Mục tiêu | Chỉ số | Kết quả đến 24/12 |
|---|---|---|
| Dữ liệu cập nhật đều | Lambda chạy phút thứ 5 mỗi giờ, ghi đủ 34 điểm | 218/218 lượt từ 14/12 21:05 đến 23/12 22:05 |
| Có lịch sử để phân tích | Backfill 90 ngày, phân vùng theo `city`/`dt` | 3.060 phân vùng |
| Truy vấn rẻ và an toàn | Mỗi truy vấn Athena quét dưới 10 MB | Truy vấn nặng nhất quét 8.250.144 byte |
| Phát hiện pipeline ngừng | Heartbeat chuyển ALARM trong khoảng 2–3 giờ và báo qua SNS | Trên QA, alarm chuyển ALARM sau 2 giờ 15 phút 17 giây (ca T11, sau khi sửa). Email ALARM và OK được thử riêng ở ca T12 |
| Người xem biết số liệu cũ | Web cảnh báo khi dữ liệu quá 2 giờ | Kiểm tra ở ca T18, T19 |
| Chi phí trong giới hạn | Dưới AWS Budget 10 USD/tháng | 0,184 USD luỹ kế tháng tại 23/12 |
| Dựng lại và dọn được | Một lệnh deploy, một lệnh xoá | Đã xoá thử stack QA bằng `cleanup.mjs` |

*Trong phạm vi*

+ Thu thập AQI (US EPA), PM2.5, PM10 và các chất khí chính mỗi giờ cho 34 điểm đại diện.
+ Data lake trên S3, truy vấn SQL bằng Athena.
+ Dashboard tĩnh song ngữ Việt/Anh, dùng tốt trên điện thoại, có bản đồ gồm quần đảo Hoàng Sa và Trường Sa.
+ Giám sát, cảnh báo email, kiểm thử T01–T20, đối chiếu chi phí, workshop hướng dẫn làm lại.

*Ngoài phạm vi*

+ Số đo trạm mặt đất và lời khuyên y tế.
+ Dự báo, học máy.
+ Tài khoản người dùng, đăng nhập, API cho bên ngoài.
+ Chạy nhiều Region hoặc cam kết độ sẵn sàng (SLA).

### 4. Kiến trúc giải pháp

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

### 5. Kế hoạch và timeline thực hiện

*Các giai đoạn và cổng nghiệm thu*

| Giai đoạn | Nội dung | Cổng nghiệm thu |
|---|---|---|
| Phase 0–1 | Chọn đề tài, Budget, thiết kế dữ liệu, sơ đồ, test tại máy | Chủ dự án duyệt thiết kế |
| Phase 2 | Lambda ingest, Scheduler, S3, IAM | Hai lượt chạy liên tiếp ghi đủ dữ liệu |
| Phase 3–5 | Backfill 90 ngày, Athena, CloudWatch, SNS | 7 truy vấn chạy được, alarm gửi email |
| Phase 6 | Dashboard S3 + CloudFront | Chạy được trên mobile 375 px và desktop |
| Phase 7 | Kiểm thử T01–T20, chạy liên tục 7 ngày, đối chiếu chi phí | Không lỗi nghiêm trọng, chi phí trong Budget |
| Phase 8 | Workshop, video demo, báo cáo, dọn dẹp | Nộp hồ sơ, xoá sạch tài nguyên |

*Timeline thực tế*

| Ngày | Công việc | Mốc |
|---|---|---|
| 02–03/12 | Chọn đề tài, viết Master Plan v2.2, dự toán 6,21 USD/tháng | Phase 0 |
| 04/12 | Tạo repo nhóm, nhận mã nguồn (PR #1), review PR #2, đặt quy tắc giữ lượt | Phase 1 được duyệt |
| 08/12 | Merge PR #3–#5: ingest chịu lỗi, giao diện, mở rộng lên 34 tỉnh, thành. Chốt giao diện Sky | 49/49 test đạt |
| 14/12 | Deploy stack `aqi-pipeline` tại Sydney, backfill 90 ngày | Phase 2–6: hai lượt liên tiếp đủ 34 điểm |
| 15–17/12 | Kiểm thử trên stack QA. Ca T11 lộ lỗi alarm Heartbeat, sửa ngày 16/12, áp dụng lên production lúc 23:13 ngày 17/12 | T11 đạt |
| 14–23/12 | Chạy liên tục trên production | 218/218 lượt, Phase 7 |
| 23/12 | Đối chiếu Cost Explorer và Budget | 0,06514 USD cho 7 ngày đầu |
| 24–30/12 | Hồ sơ nghiệm thu, workshop, báo cáo cá nhân, demo | Phase 8 |
| 31/12 | Nộp báo cáo, xoá stack production bằng `cleanup.mjs` | Kết thúc |

Nhóm làm theo **lượt**: tại một thời điểm chỉ một thành viên được thao tác lên stack dùng chung. Người đang giữ lượt được ghi trong tài liệu trạng thái dự án. Tài khoản AWS dùng cho dự án là tài khoản của bạn cùng nhóm.

### 6. Dự toán ngân sách và chi phí

*6.1 Dự toán theo dịch vụ*

Lập bằng AWS Pricing Calculator (estimate `FCAJ-AQI-Pipeline-Sydney-Phase-0`), giá niêm yết tại Sydney (`ap-southeast-2`) cho 30 ngày, **chưa trừ Free Tier và credits**. Thiết kế ban đầu: 5 thành phố.

| Dịch vụ | Khối lượng giả định mỗi tháng | USD/tháng | Tỷ trọng |
|---|---|---:|---:|
| CloudWatch | 7 custom metric (2,10), 8 alarm (0,80), 1 dashboard (3,00), log và Logs Insights | 5,9716 | 96,2% |
| CloudFront | 1 GB ra người xem châu Á, 20.000 request HTTPS | 0,1440 | 2,3% |
| S3 Standard | 0,05 GB-tháng, 9.000 PUT/LIST, 20.000 GET | 0,0596 | 1,0% |
| Lambda Arm64 | 750 lượt × 8 giây × 256 MB | 0,0202 | 0,3% |
| Athena | 200 truy vấn × mức tối thiểu 10 MB | 0,0100 | 0,2% |
| SNS | 100 request, 100 email | 0,0021 | < 0,1% |
| EventBridge Scheduler | 750 lượt | 0,0009 | < 0,1% |
| **Tổng** | | **6,21** | 100% |

*6.2 Khi mở rộng lên 34 điểm*

| Thay đổi so với bản 5 thành phố | USD tăng thêm |
|---|---:|
| CloudFront: truyền ra từ 1 lên 6 GB (tệp `dashboard.json` khoảng 290 KB) | 0,6000 |
| S3: số PUT tăng theo 34 điểm, thêm một lần backfill 90 ngày, dung lượng lên 0,5 GB-tháng | 0,2553 |
| CloudWatch: dự phòng thêm log | 0,0703 |
| Lambda: thời lượng mỗi lượt từ 8 lên 30 giây | 0,0550 |
| **Tổng sau mở rộng** | **≈ 7,19 USD/tháng** |

*6.3 Thực tế so với dự toán*

| | USD |
|---|---:|
| Dự toán 34 điểm, quy ra 7 ngày | ≈ 1,68 |
| **Cost Explorer 15–21/12 (UTC), toàn tài khoản, trước credits** | **0,06514** |
| Sau credits | 0,00 |
| AWS Budget luỹ kế tháng tại 23/12 | 0,184 / 10 |

*Nhận xét*

+ Gần như toàn bộ dự toán là CloudWatch. Riêng dashboard đã là 3 USD, gần một nửa tổng. Phần xử lý dữ liệu (Lambda, S3, Athena, Scheduler) chưa tới 0,10 USD/tháng, đúng như kỳ vọng khi chọn serverless thay cho EC2.
+ Thực tế thấp hơn dự toán khoảng 25 lần. Lý do chính nhiều khả năng là dự toán không trừ bậc miễn phí của CloudWatch (custom metric, alarm và dashboard đều có hạn mức miễn phí hằng tháng), trong khi đó lại là khoản lớn nhất.
+ Số Cost Explorer là của cả tài khoản, gồm cả stack QA, nên chưa tách được riêng cho production.
+ Muốn giảm chi phí khi hết Free Tier: bỏ CloudWatch dashboard trước (dùng trang web và alarm thay thế), giữ lại các alarm.

AWS Budget đặt 10 USD/tháng, cảnh báo ở 5 USD và 10 USD.

### 7. Rủi ro và cách giảm thiểu

| Rủi ro | Ảnh hưởng | Cách giảm thiểu |
|---|---|---|
| Open-Meteo lỗi hoặc chậm | Thiếu dữ liệu một giờ | Timeout và thử lại; một điểm lỗi không làm hỏng cả lượt; ghi đè cả ngày nên tự lấp chỗ thiếu |
| Pipeline ngừng mà không ai biết | Dashboard hiện số cũ | Alarm Heartbeat coi "thiếu dữ liệu" là lỗi; web đánh dấu dữ liệu cũ |
| Chi phí vượt dự kiến | Mất credits | Budget, giới hạn quét Athena, log giữ 14 ngày |
| Lộ dữ liệu hoặc khoá truy cập | Rủi ro bảo mật | Bucket private, OAC, IAM quyền tối thiểu, không commit khoá |
| Nhiều người cùng deploy | Ghi đè stack của nhau | Quy tắc giữ lượt deploy |

### 8. Kết quả mong đợi

- Dashboard công khai cập nhật mỗi giờ cho 34 tỉnh, thành, song ngữ Việt/Anh, dùng tốt trên điện thoại.
- Kho dữ liệu lịch sử truy vấn được bằng SQL, ví dụ giờ cao điểm PM2.5 hay số ngày vượt khuyến cáo WHO.
- Cảnh báo email khi AQI cao hoặc khi pipeline ngừng.
- Một Workshop song ngữ cho người khác làm lại từ đầu và dọn dẹp sạch sau khi xong.
