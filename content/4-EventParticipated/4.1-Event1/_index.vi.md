---
title: "Cloud Mastery × FCAJ: CloudOps"
date: 2026-12-12
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

# Bài thu hoạch "Cloud Mastery × FCAJ: CloudOps"

| Mục | Thông tin |
| --- | --- |
| Tên sự kiện | Cloud Mastery × FCAJ, chủ đề CloudOps |
| Thời gian | Sáng thứ Bảy, 12/12/2026 |
| Địa điểm | Tầng 26, tòa nhà Bitexco, TP. Hồ Chí Minh |
| Đơn vị tổ chức | Đại học FPT phối hợp với First Cloud AI Journey (FCAJ) |
| Vai trò tham gia | Người tham dự |

### Mục đích của sự kiện

Đây là buổi khép lại chuỗi Cloud Mastery (trước đó có chủ đề AI in Enterprise). Buổi này tập trung vào vận hành hệ thống trên cloud ở quy mô doanh nghiệp: phát hành phần mềm an toàn, tự động hóa vận hành, kết nối mạng nhiều tài khoản và chuẩn bị cho sự cố hạ tầng.

### Diễn giả

- **Duy Khánh** (NAB): From Secure Code to Safe Release
- **Phúc Khang** (thành viên FCAJ): Build, Heal, Break: The Journey Toward Autonomous Cloud Operations on AWS
- **Lê Lực** (LPC Co., Ltd) và **Duy Khiêm** (Styl Solutions): VPC Peering & Transit Gateway: Connecting the Sky
- **Đỗ Hoàng Hiếu** (LPC Co., Ltd): Collapse or Survive, khi một Availability Zone sập

MC của buổi là Xuân An.

### Nội dung chính tiếp thu

- **Đưa bảo mật lên sớm, phát hành không downtime.** Quét lỗ hổng (ví dụ Snyk) ngay khi viết code thay vì đợi đến lúc release. Khi đưa tính năng mới ra, chọn Rolling, Blue/Green hoặc Canary tùy mức rủi ro, kèm Feature Flag để tắt nhanh nếu có lỗi.
- **Build, Break, Heal.** Khi đội vận hành quá tải vì xử lý yêu cầu thủ công, nên cho developer tự phục vụ (Backstage, môi trường tạm cho từng Pull Request). Sau đó chủ động "phá thử" có kiểm soát bằng AWS FIS, rồi xây vòng tự phục hồi, hướng tới Agentic Ops.
- **VPC Peering hay Transit Gateway.** Peering hợp khi chỉ vài VPC nối trực tiếp với nhau. Khi số tài khoản tăng như trong ngân hàng, Transit Gateway làm trạm trung chuyển, kết hợp Inspection VPC để kiểm soát lưu lượng và VPN/Direct Connect cho hybrid cloud.
- **Khi một AZ sập.** Nhiều kiến trúc Multi-AZ đúng trên giấy vẫn sập vì "lỗi xám" (gray failure): thành phần chưa chết hẳn nên health check vẫn báo ổn. Anh Hiếu nói về RTO/RPO/SLO, nguyên tắc Static Stability (chuẩn bị sẵn năng lực dự phòng, không đợi lúc sự cố mới scale) và dùng ARC Zonal Shift để chuyển tải khỏi AZ lỗi.
- Cuối buổi có trò chơi "đồng lòng diệt boss" trên nền tảng do đội FCAJ tự làm. Cả hội trường cùng trả lời câu hỏi để hạ boss, vui hơn một bài kiểm tra thông thường.

### Bài học rút ra và áp dụng vào dự án

- **Phải thử hỏng thì mới biết giám sát có chạy.** Phần Break trùng đúng với bài học của nhóm ở trang 5.7: alarm Heartbeat nhìn cấu hình thì đúng, nhưng chỉ khi tắt nguồn dữ liệu thật mới thấy nó báo trễ 4 giờ. Sau buổi này tôi hiểu đó là một dạng chaos test nhỏ, và nên làm sớm chứ không đợi cuối dự án.
- **Static Stability trong một hệ thống nhỏ.** Dashboard của nhóm đọc `dashboard.json` tĩnh trên S3 qua CloudFront. Nếu Lambda ingest lỗi, trang vẫn mở được với dữ liệu lần chạy gần nhất và hiện cảnh báo dữ liệu cũ. Lúc đầu tôi chọn cách này vì rẻ; nghe phần Static Stability mới thấy đây cũng là cách giữ trang sống khi một phần phía sau hỏng.
- **Phát hành an toàn.** Lỗi cache 24 giờ khiến người xem nhận `app.js` cũ (trang 5.5) là ví dụ nhỏ của một lần release thiếu kiểm soát. Nếu làm tiếp, tôi muốn thêm bước kiểm thử tự động trước `deploy-web` và có cách quay về bản trước thật nhanh.
- Phần mạng nhiều tài khoản chưa áp dụng được vì dự án chỉ dùng một tài khoản và không có VPC, nhưng tôi ghi lại để dùng khi làm hệ thống lớn hơn.

### Hình ảnh check-in

![Ảnh check-in sự kiện 12/12/2026](/images/4-Event/event1.jpg)

*Tôi (khoanh đỏ) ngồi nghe phiên chia sẻ tại tầng 26 Bitexco.*
