# Hướng dẫn hoàn thiện báo cáo

File này không xuất hiện trên site (Hugo chỉ dựng thư mục `content/`). Mỗi trang có hai bản: `_index.vi.md` (tiếng Việt) và `_index.md` (tiếng Anh). Khi sửa nhớ sửa cả hai.

## 1. So sánh với bài mẫu (NGUYỄN PHÚ HÀO, nhóm CloudFive)

Số liệu đếm trên bản tiếng Việt, ngày 24/12/2026.

| Mục | Bài mình: trang / chữ / ảnh | Bài mẫu: trang / chữ / ảnh | Nhận xét |
|---|---|---|---|
| Trang chủ | 1 / 179 / 1 | 1 / 127 / 1 | Bài mẫu có thêm **Mã số sinh viên**. Ảnh đại diện của mình **vẫn là ảnh mặc định của template** |
| 1. Worklog | 13 / 2.731 / 0 | 13 / 4.955 / 0 | Bài mẫu viết từng ngày dài hơn và mỗi tuần có thêm mục "Liên hệ với kiến trúc tổng thể". Bài mình có cột tài liệu tham khảo cho mọi dòng, bài mẫu không có |
| 2. Proposal | 1 / 1.009 / 1 | 1 / 4.363 / 1 | Bài mẫu có mục **Mục tiêu và phạm vi**, **timeline theo tuần**, **bảng chi phí từng dịch vụ** (lượng dùng, đơn giá, tỷ trọng), chi phí tháng demo so với chạy 24/7. Bài mình mới có 2 dòng tổng |
| 3. Blog | 2 / 93 / 0 | 4 / 986 / 3 | Bài mẫu có 3 bài, mỗi bài kèm ảnh chụp bài đăng |
| 4. Sự kiện | 4 / 264 / 3 (ảnh chưa có) | 4 / 4.936 / 3 | Mỗi sự kiện của bài mẫu khoảng 1.200 chữ: bảng thông tin, diễn giả, bối cảnh, mục tiêu, nội dung chính, bài học, **ứng dụng vào dự án**, đánh giá, ảnh check-in |
| 5. Workshop | 11 / 5.039 / 30 | 51 / 13.107 / 123 | Khác biệt lớn nhất, xem mục 2 |
| 6. Tự đánh giá | 1 / 559 / 0 | 1 / 1.131 / 0 | Cùng dạng bảng ☐/✅. Bài mẫu viết nhận xét dài hơn cho từng tiêu chí |
| 7. Feedback | 1 / 294 / 0 | 1 / 2.077 / 0 | Bài mẫu có 6 ý (môi trường, mentor, liên hệ chuyên ngành, kỹ năng, teamwork, chính sách), mức hài lòng, cần cải thiện, có giới thiệu không, hướng đi tiếp |

## 2. Workshop: vì sao bài mẫu có 123 ảnh

Bài mẫu tạo từng dịch vụ **bằng tay trên AWS Console**. Bước nào cũng ghi đường đi trong Console (ví dụ **Amazon S3 → Create bucket**), giá trị cần điền và một ảnh chụp. Ngoài ra bài mẫu có thêm:

* **5.4 Kiểm thử**, chia thành alarm và các kịch bản lỗi web, có cột "Kết quả thực tế".
* **5.5 Dọn dẹp**, chia theo từng phần.
* **5.6 Demo**, có kịch bản quay video 7–9 phút.
* **5.7 Troubleshooting**, ghi các sự cố đã gặp, cách xử lý và bài học.

Dự án của mình triển khai bằng **AWS SAM** (một lệnh `sam deploy` tạo cả 26 tài nguyên), nên không cần bấm tạo từng dịch vụ trên Console. Nếu viết lại thành các bước bấm Console thì sẽ không đúng với cách nhóm đã làm. Cách vừa trung thực vừa đủ ảnh Console: **giữ SAM, mỗi trang có mục "Kiểm tra trên AWS Console"** (đã thêm sẵn) với ảnh chụp thật do bạn cùng nhóm chụp, liệt kê trong [SCREENSHOTS.md](SCREENSHOTS.md) (22 ảnh). Bài mẫu còn có trang Troubleshooting; bài mình đã thêm trang 5.11.

Hiện tất cả ảnh trong `static/images/5-Workshop/` là kết quả lệnh CLI/API dựng thành hình, không phải ảnh Console. Barem trừ **0,3 điểm cho mỗi phần thiếu ảnh AWS Console**.

## 3. Chia việc

Theo cách nhóm thống nhất ngày 24/12: **phần chung** làm một lần, dùng cho cả hai bài. **Phần cá nhân** mỗi người tự viết; bạn cùng nhóm viết bài của mình dựa trên bài này theo hướng ngược lại (phần mình làm gì thì bạn ấy ghi phần còn lại).

| Phần | Loại | Ai làm | Trạng thái |
|---|---|---|---|
| Proposal (8 mục, timeline, chi phí từng dịch vụ) | Chung | Hùng (Claude soạn), bạn cùng nhóm rà | Đã xong bản đầy đủ |
| Sơ đồ kiến trúc | Chung | Cả nhóm cùng chỉnh tay trên draw.io | Cần chỉnh (tránh bị coi là do AI tạo, −1 điểm) |
| Workshop 5.1–5.11 | Chung | Hùng viết nội dung | Đã có chỗ chèn ảnh Console ở mỗi trang |
| Ảnh AWS Console (22 ảnh) | Chung | **Bạn cùng nhóm** (tài khoản AWS của bạn ấy) | Gửi [SCREENSHOTS.md](SCREENSHOTS.md) cho bạn ấy |
| Demo (link + video) | Chung | Video bạn cùng nhóm đã quay; link CloudFront chạy đến 31/12 | Đã có trang 5.10 |
| Worklog | Cá nhân | Hùng | Tuần 1–7 cần sửa cho khớp thực tế |
| Sự kiện (3) | Cá nhân | Hùng | Chờ thông tin và ảnh |
| Blog (+0,6, không bắt buộc) | Cá nhân | Hùng tự viết | Tuỳ chọn |
| Tự đánh giá, Feedback | Cá nhân | Hùng | Chờ ý kiến |
| Thông tin cá nhân, avatar | Cá nhân | Hùng | Thiếu avatar |

## 4. Việc tiếp theo

### Việc của bạn cùng nhóm

1. Chụp 22 ảnh Console theo [SCREENSHOTS.md](SCREENSHOTS.md), che Account ID, đặt đúng tên file.
2. Đưa ảnh lên repo nhóm (`workshop/static/images/5-Workshop/console/`) hoặc gửi cho Hùng. Hùng chép vào `static/images/5-Workshop/console/` của báo cáo này, ảnh tự hiện ở các trang.
3. Rà Proposal và Workshop (phần chung). Nếu thấy sai số liệu thì báo để sửa ở cả hai bài.

### Việc của Hùng

1. **Sự kiện:** mỗi sự kiện gửi Claude tên, ngày giờ, địa điểm, đơn vị tổ chức, vai trò, nội dung chính, điều học được, áp dụng vào dự án; ảnh check-in rõ mặt lưu thành `static/images/4-Event/event1.jpg`… `event3.jpg`. Không bịa sự kiện, vì khai gian làm Thái độ = 0.
2. **Avatar:** thay `static/images/avatar.png` bằng ảnh thẻ (giữ tên file). Mã số sinh viên nếu muốn ghi.
3. **Worklog tuần 1–7:** sửa cho khớp những gì đã học thật (lab đã làm, ngày nghỉ).
4. **Tự đánh giá và Feedback:** kể cho Claude: môi trường FCAJ, mentor, liên hệ với ngành IT, kỹ năng tiến bộ và còn yếu, làm việc nhóm, mức hài lòng 1–10, góp ý, có giới thiệu bạn bè không, hướng đi sau FCAJ.
5. **Sơ đồ kiến trúc:** cùng bạn cùng nhóm mở `static/images/5-Workshop/5.1-Workshop-overview/architecture.drawio` trên draw.io, tự chỉnh bố cục, nhãn, màu; xuất PNG đè lên `architecture.png` (cả ở `2-Proposal/`).
6. (Tuỳ chọn) Blog cá nhân tự viết, đăng tên thật.

### Lịch đề xuất đến 31/12

| Ngày | Bạn cùng nhóm | Hùng |
|---|---|---|
| 25/12 | Chụp ảnh Console | Avatar, gửi thông tin sự kiện |
| 26/12 | Gửi ảnh, rà Proposal/Workshop | Sửa worklog tuần 1–7, ý kiến cho Tự đánh giá/Feedback |
| 27–28/12 | Cùng chỉnh sơ đồ kiến trúc | Cùng chỉnh sơ đồ kiến trúc; Claude chèn ảnh, viết sự kiện |
| 29/12 | Demo nhóm | Rà toàn bộ site (VI và EN) |
| 30/12 | | Sửa lần cuối, push |
| 31/12 | Xoá stack sau khi cả hai đã nộp | Nộp link `https://thiujt.github.io/FCAJ-Report/` |

## 5. Xem trước và đưa lên

* **Xem trên máy:** trong thư mục này chạy `hugo server`, mở `http://localhost:1313/FCAJ-Report/` (tiếng Anh) và `http://localhost:1313/FCAJ-Report/vi/` (tiếng Việt). Lưu file là trang tự tải lại.
* **Đưa lên:** `git push` lên `main`. GitHub Actions tự build, khoảng 1–2 phút sau site cập nhật tại `https://thiujt.github.io/FCAJ-Report/`.
* **Bảo mật:** không đưa access key, Account ID thật hay file `.env` vào nội dung hoặc ảnh.

## 6. Đối chiếu với quy định FCAJ (trang "Nội dung bắt buộc", "Yêu cầu", "Tiêu chuẩn")

| Yêu cầu | Trạng thái |
|---|---|
| Song ngữ Việt/Anh cho mọi phần | ✅ Có cả hai bản |
| Thông tin sinh viên: họ tên, **số điện thoại**, email, trường, ngành, công ty, vị trí, thời gian | ✅ Đủ (số điện thoại là mục bắt buộc) |
| Worklog tuần 1→12: công việc, kết quả, references | ✅ Có; tuần 1–7 cần sửa cho đúng thực tế |
| Proposal: tổng quan, mục tiêu & phạm vi, vấn đề, kiến trúc, timeline, dự toán, rủi ro | ✅ 8 mục |
| Proposal và Workshop dùng chung nội dung nhóm | ✅ Được phép theo quy định |
| Worklog, Events, Self-evaluation, Feedback tự viết, không giống hoàn toàn giữa các thành viên | ⚠ Bạn cùng nhóm phải tự viết phần của mình |
| Blog: **bài cá nhân**, tự viết, tác giả rõ ràng, mỗi cá nhân có bài được duyệt mới được +0,6 | ⚠ Một người đăng thì chỉ người đó được cộng; không ghi bài của người khác là của mình |
| Events ≥ 3: tên, thời gian, địa điểm, vai trò, nội dung, ảnh rõ mặt, bài học | ⏳ Khung đã đủ ô, chờ thông tin và ảnh |
| Workshop: overview, prerequisite (tài khoản, công cụ, **quyền IAM**), kiến trúc & data flow, step-by-step, testing (logs/metrics/alerts, lệnh test, kịch bản lỗi), clean-up, demo | ✅ 5.1–5.11 |
| Ảnh **AWS Console** chứng minh tài nguyên | ⏳ Chờ bạn cùng nhóm chụp 22 ảnh |
| COST: Pricing Calculator, tối ưu chi phí, clean-up | ✅ Proposal mục 6, Workshop 5.8 (có bảng tối ưu chi phí), 5.9 |
| Sơ đồ tự vẽ, icon AWS chính thức, không do GenAI tạo 100% | ⚠ Cả nhóm cần chỉnh tay trên draw.io |
| Self-evaluation đúng 8 tiêu chí, Tốt/Khá/Trung bình + nhận xét | ✅ Đã đổi sang 8 tiêu chí (bản nháp, tự chỉnh) |
| Feedback: cảm nhận, mức hài lòng, cần cải thiện, có giới thiệu không và vì sao | ⏳ Khung đủ, chờ ý kiến thật (mức hài lòng để trống) |
| Troubleshooting & định hướng phát triển | ✅ 5.11, 5.9 |
| **Nộp bài:** mỗi cá nhân nộp Workshop link + báo cáo trên FCAJ Portal; **trưởng nhóm** nộp thêm file summary `.md` và file kiến trúc `.xml` trên FCAJ Submission | ⏳ File `.xml` đã có (`static/images/5-Workshop/5.1-Workshop-overview/architecture.xml`); summary `.md` cần soạn theo mẫu của trang FCAJ Submission |
