---
title : "Sự cố và cách xử lý"
date : 2026-12-24
weight : 11
chapter : false
pre : " <b> 5.11. </b> "
---

#### Các sự cố nhóm đã gặp

| Ngày | Sự cố | Nguyên nhân | Cách xử lý |
|---|---|---|---|
| 04/12 | Hai thành viên có thể cùng chạy `sam deploy` lên một stack dùng chung | Chỉ có một tài khoản AWS và một stack | Quy tắc **giữ lượt**: ghi tên vào mục "Lượt hiện tại" trong tài liệu trạng thái trước khi deploy, xong thì nhả lượt |
| 15/12 | Ca T11: tắt lịch chạy lúc 10:49 nhưng alarm Heartbeat đến 14:50 mới bật | Khi kỳ gần nhất trống, CloudWatch lùi về các điểm dữ liệu cũ còn "tốt"; `TreatMissingData` chỉ áp dụng khi cả khoảng lùi đều trống | Dùng `FILL(age, 181)` với 9 kỳ 15 phút. Thử lại: báo sau 2 giờ 15 phút 17 giây. Chi tiết ở [trang 5.7](../5.7-monitoring/) |
| 16/12 | Đã sửa lỗi nút Back/Forward nhưng người xem vẫn gặp lỗi cũ | Mọi tệp đều cache 24 giờ, tên `app.js` không có mã phiên bản | Rút cache HTML/CSS/JS xuống 60 giây và invalidate `/assets/*` sau mỗi lần deploy ([trang 5.5](../5.5-web-dashboard/)) |
| 21/12 | Mốc chạy liên tục 7 ngày: site vẫn chạy bản giao diện cũ | Bản sửa nằm trên nhánh riêng, chưa được gộp và deploy | Gộp các nhánh vào `integration/phase-7`, chạy lại bộ test. Ngay trong ngày 21/12, bạn cùng nhóm cập nhật JS/CSS trên production và đối chiếu SHA-256 các tệp từ CloudFront khớp commit `3dfdf47` |
| 21/12 | Xung đột khi gộp `PHASE-6-7-CHECKLIST.md` | Hai người cùng sửa một tài liệu nghiệm thu | Giữ nội dung của người vừa kiểm chứng trên AWS, thêm ghi chú về phần chưa deploy |

#### Lỗi thường gặp khi tự làm lại workshop

| Hiện tượng | Kiểm tra | Cách xử lý |
|---|---|---|
| Lệnh trong workshop báo lỗi cú pháp trên Windows | Đang chạy trong PowerShell hay cmd | Chạy bằng **Git Bash** |
| `sam deploy` báo sai tài khoản hoặc hết hạn đăng nhập | `aws sts get-caller-identity --profile fcaj-workshop` | Đăng nhập lại bằng `aws login`, kiểm tra Region `ap-southeast-2` |
| Không nhận email cảnh báo | SNS → Subscriptions | Bấm link xác nhận trong email đầu tiên (trạng thái phải là `Confirmed`) |
| Truy vấn Athena bị huỷ vì vượt giới hạn quét | Câu SQL có lọc theo `city` và `dt` không | Thêm điều kiện phân vùng; workgroup chặn ở 10 MB là có chủ đích |
| Dashboard hiện dải cảnh báo "dữ liệu cũ" | Scheduler có Enabled không; log Lambda lượt gần nhất | Sửa lỗi trong log rồi gọi tay một lượt `hourly` (trang 5.4, bước 3) |
| Sửa giao diện xong nhưng trình duyệt vẫn hiện bản cũ | Header `Cache-Control` của `app.js` | Chạy lại `deploy-web.mjs` (có invalidate), chờ khoảng 1 phút |
| Xoá stack báo lỗi vì bucket còn dữ liệu | Có lượt Lambda nào ghi thêm tệp trong lúc xoá không | Dùng `cleanup.mjs` thay vì xoá tay: script dừng Lambda trước, làm rỗng bucket, nếu lỗi thì làm rỗng lại và thử lần hai |

#### Kiểm tra trên AWS Console

Region **Asia Pacific (Sydney)**. Ảnh chụp từ tài khoản AWS của nhóm; Account ID và thông tin liên hệ đã được ẩn.

1. **CloudWatch → Alarms → `aqi-pipeline-heartbeat`**: cấu hình sau khi sửa sự cố ngày 15/12, dùng `FILL(age, 181)`, kỳ 15 phút, 9/9 kỳ.

{{< console file="5.7-heartbeat-details.png" alt="Cấu hình Heartbeat dùng FILL(age, 181), chu kỳ 15 phút và ngưỡng trên 180 phút trong 9 điểm liên tiếp" >}}

#### Bài học

+ **Thử thật thay vì tin cấu hình.** Lỗi alarm chỉ lộ ra khi tắt hẳn nguồn dữ liệu và đo thời gian.
+ **Kiểm tra bản đang chạy, không chỉ kiểm tra nhánh.** Code đã sửa chưa chắc đã lên production; nên so tệp trên CloudFront với commit sau mỗi lần deploy.
+ **Một tài khoản chung cần luật chơi.** Quy tắc giữ lượt giúp nhóm không ghi đè stack của nhau suốt dự án.
