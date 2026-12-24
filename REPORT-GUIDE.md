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

Dự án của mình triển khai bằng **AWS SAM** (một lệnh `sam deploy` tạo cả 26 tài nguyên), nên không cần bấm tạo từng dịch vụ trên Console. Nếu viết lại thành các bước bấm Console thì sẽ không đúng với cách nhóm đã làm. Cách vừa trung thực vừa đủ ảnh Console: **giữ SAM, nhưng mỗi trang thêm mục "Kiểm tra trên AWS Console"** kèm ảnh chụp thật, liệt kê trong [SCREENSHOTS.md](SCREENSHOTS.md) (23 ảnh). Lúc đó Workshop có khoảng 50 ảnh, trong đó khoảng 23 ảnh là Console thật.

Hiện tất cả ảnh trong `static/images/5-Workshop/` là kết quả lệnh CLI/API dựng thành hình, không phải ảnh Console. Barem trừ **0,3 điểm cho mỗi phần thiếu ảnh AWS Console**.

## 3. Việc cần làm, theo thứ tự

### Bước 1: Chụp ảnh AWS Console (làm sớm nhất, trước khi xoá stack ngày 31/12)

1. Đăng nhập Console bằng IAM user của dự án, chọn Region **Asia Pacific (Sydney)**.
2. Đi lần lượt 23 màn hình trong [SCREENSHOTS.md](SCREENSHOTS.md). Dùng **Win + Shift + S**, chụp cả thanh dịch vụ AWS phía trên.
3. **Che Account ID** (góc phải trên) và email: dán ảnh vào Paint, tô đè một hình chữ nhật rồi lưu PNG.
4. Lưu vào `static/images/5-Workshop/console/` với **đúng tên file** trong danh sách.
5. Báo Claude để chèn ảnh vào các trang 5.2–5.10, kèm chú thích.

### Bước 2: Sự kiện (3 sự kiện)

Mỗi sự kiện, gửi Claude:

* Tên sự kiện, ngày giờ, địa điểm, đơn vị tổ chức, vai trò (người tham dự, tình nguyện viên…).
* Diễn giả (nếu nhớ), 3–5 nội dung chính bạn nghe được.
* Điều bạn học được và áp dụng được gì vào dự án Air Quality.
* Ảnh check-in **rõ mặt**, lưu thành `static/images/4-Event/event1.jpg`, `event2.jpg`, `event3.jpg`.

Claude viết thành bài thu hoạch theo bố cục của bài mẫu (bảng thông tin → bối cảnh → nội dung → bài học → ứng dụng vào dự án → đánh giá → ảnh). Không tự bịa sự kiện, vì barem cho 0 điểm Thái độ nếu khai gian.

### Bước 3: Thông tin cá nhân

* Thay `static/images/avatar.png` bằng ảnh thẻ của bạn (giữ tên file).
* Gửi **mã số sinh viên** Greenwich nếu muốn ghi như bài mẫu (không bắt buộc).
* Quyết định có công khai số điện thoại không. Bài mẫu có công khai.

### Bước 4: Worklog tuần 1–7

Tuần 1–7 hiện soạn theo lộ trình FCAJ chung. Mở từng tuần trong `content/1-Worklog/` và sửa cho khớp những gì bạn thật sự đã học, lab nào đã làm, ngày nào nghỉ. Có thể dựa vào lịch sử lab trên FCAJ Portal, ảnh chụp cũ, tin nhắn nhóm. Nếu muốn dài như bài mẫu, mỗi tuần thêm một mục ngắn "Liên hệ với dự án": kiến thức tuần đó được dùng ở đâu trong Air Quality Pipeline.

### Bước 5: Sơ đồ kiến trúc

Mở `static/images/5-Workshop/5.1-Workshop-overview/architecture.drawio` bằng draw.io (app hoặc app.diagrams.net), tự sắp lại bố cục, nhãn, màu theo ý bạn, rồi xuất PNG đè lên `architecture.png` (cả ở `2-Proposal/`). Barem trừ **1 điểm** nếu sơ đồ hoàn toàn do AI tạo.

### Bước 6: Tự đánh giá và Feedback

Đây là ý kiến cá nhân, nên bạn cần viết hoặc ít nhất kể cho Claude nghe. Gợi ý câu hỏi theo bố cục bài mẫu:

* Môi trường FCAJ thế nào? Mentor và ban tổ chức hỗ trợ ra sao?
* Kiến thức nào liên quan ngành IT ở trường?
* Kỹ năng nào tiến bộ nhất, kỹ năng nào còn yếu?
* Làm việc nhóm với bạn cùng nhóm thế nào?
* Mức hài lòng (1–10), điều muốn FCAJ cải thiện, có giới thiệu cho bạn bè không, sau FCAJ định làm gì.

### Bước 7 (không bắt buộc, +0,6): Blog cá nhân

Tự viết một bài, ví dụ về lỗi alarm Heartbeat báo trễ 4 giờ (trang 5.7). Không dịch, đăng tên thật lên AWS Study Group hoặc blog cá nhân, rồi gửi link và ảnh chụp bài đăng.

## 4. Lịch đề xuất đến 31/12

| Ngày | Việc |
|---|---|
| 25/12 | Bước 1: chụp ảnh Console. Bước 3: avatar, mã số sinh viên |
| 26/12 | Bước 2: gửi thông tin và ảnh 3 sự kiện |
| 27/12 | Bước 4: sửa worklog tuần 1–7. Bước 6: ý kiến cho Tự đánh giá và Feedback |
| 28/12 | Bước 5: chỉnh sơ đồ kiến trúc |
| 29/12 | Demo với nhóm. Rà toàn bộ site (VI và EN) |
| 30/12 | Sửa lần cuối, push |
| 31/12 | Nộp link `https://thiujt.github.io/FCAJ-Report/`. Sau khi nộp: xoá stack bằng `cleanup.mjs`, chụp CloudFormation (Deleted) bổ sung vào 5.9 |

## 5. Xem trước và đưa lên

* **Xem trên máy:** trong thư mục này chạy `hugo server`, mở `http://localhost:1313/FCAJ-Report/` (tiếng Anh) và `http://localhost:1313/FCAJ-Report/vi/` (tiếng Việt). Lưu file là trang tự tải lại.
* **Đưa lên:** `git push` lên `main`. GitHub Actions tự build, khoảng 1–2 phút sau site cập nhật tại `https://thiujt.github.io/FCAJ-Report/`.
* **Bảo mật:** không đưa access key, Account ID thật hay file `.env` vào nội dung hoặc ảnh.
