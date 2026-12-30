---
title : "Dashboard công khai qua CloudFront"
date : 2026-12-24
weight : 5
chapter : false
pre : " <b> 5.5. </b> "
---

Đây là phần tôi phụ trách. Trang này giải thích vì sao dashboard được làm như vậy, không chỉ liệt kê các bước.

#### Ràng buộc thiết kế

| Ràng buộc | Hệ quả cho giao diện |
|---|---|
| Không có API, chỉ có một tệp `dashboard.json` | Mọi thứ (bản đồ, bảng xếp hạng, biểu đồ) dựng ở trình duyệt từ một lần tải |
| CloudFront gắn CSP `default-src 'self'` | Không dùng CDN, Google Fonts hay script ngoài. Chart.js và font (Be Vietnam Pro, Bricolage Grotesque) được tự host trong `assets/` |
| Người xem chủ yếu dùng điện thoại | Thiết kế từ khổ 375 px trở lên. Danh sách 34 tỉnh thay cho bảng nhiều cột |
| Dữ liệu là mô hình, có thể cũ | Luôn hiện "Cập nhật lúc …". Quá 2 giờ thì hiện cảnh báo dữ liệu cũ |
| Người xem cả Việt lẫn nước ngoài | Chuyển Việt/Anh ngay trên trang, lưu lựa chọn trong `localStorage` |

#### Giao diện "Sky"

Xem trực tiếp: [https://d24mmvmp0on6hb.cloudfront.net/](https://d24mmvmp0on6hb.cloudfront.net/)

![Dashboard trên CloudFront](/images/5-Workshop/5.4-Publish-and-load-data/dashboard.png)

Tôi làm hai vòng thiết kế. Vòng đầu (04/12) dùng các thẻ số liệu có viền. Tôi thấy trang giống nhiều dashboard mẫu và chưa làm nổi bật mức AQI, nên làm lại. Vòng hai (08/12) là giao diện **Sky**:

+ **Phần đầu trang là bầu trời đêm**. Màu nền đổi theo mức AQI của tỉnh đang chọn (xanh → vàng → cam → đỏ → tím), nên nhìn lướt cũng biết không khí đang tốt hay xấu.
+ **Thanh phân bố toàn quốc**: một thanh ngang cho biết bao nhiêu tỉnh đang ở từng mức AQI.
+ **Bảng xếp hạng 34 tỉnh** sắp theo AQI. Chọn một tỉnh sẽ cập nhật cả trang, và địa chỉ trang có thêm `?location=` để chia sẻ đúng tỉnh đó.
+ **Bản đồ Việt Nam** vẽ bằng SVG, có **quần đảo Hoàng Sa và Trường Sa** với nhãn song ngữ.
+ **Biểu đồ** xu hướng theo giờ (24 giờ, 3 ngày, 7 ngày) và giờ PM2.5 trung bình cao nhất trong ngày.
+ Hiệu ứng xuất hiện khi cuộn trang. Toàn bộ hiệu ứng tắt khi hệ điều hành bật `prefers-reduced-motion`.

Màu và chữ của từng mức AQI theo thang US EPA. Hàm phân loại có unit test ở các mức biên 50/51, 100/101, 150/151 (ca kiểm thử T17).

#### Các trạng thái mà trang phải xử lý

| Tình huống | Trang hiển thị |
|---|---|
| Đang tải | Dòng trạng thái "Đang tải", các số liệu chưa hiện |
| Một tỉnh bị lỗi ở lượt gần nhất | Tỉnh đó đánh dấu "cũ", các tỉnh khác bình thường |
| Toàn bộ dữ liệu quá 2 giờ | Dải cảnh báo dữ liệu cũ kèm phần **Xem thêm** giải thích lý do |
| JSON lỗi, rỗng hoặc mất mạng | Thông báo lỗi và nút **Thử lại**, trang không vỡ |

Các trạng thái này được kiểm tra trong ca T18 và T19 (trang 5.8).

#### Đưa lên CloudFront và chuyện cache

```bash
node scripts/deploy-web.mjs
```

Tên tệp JS/CSS không có mã phiên bản. Vì vậy HTML, CSS và JS cần được làm mới cùng lúc, nếu không trình duyệt có thể ghép HTML mới với JS cũ. Script đặt:

| Loại tệp | `Cache-Control` |
|---|---|
| `.html`, `.css`, `.js` | `public, max-age=60` |
| Font, ảnh | `public, max-age=86400` |
| `data/dashboard.json` (Lambda ghi) | `public, max-age=300` |

Sau khi upload, script invalidate `/`, `/index.html`, `/about.html` và `/assets/*`.

{{% notice info %}}
**Bài học.** Bản đầu để mọi tệp cache 24 giờ. Khi nhóm sửa lỗi nút Back/Forward của trình duyệt, người xem vẫn nhận `app.js` cũ cho đến khi invalidate. Tôi rút thời gian cache của HTML/CSS/JS xuống 60 giây. Sau đó bạn cùng nhóm tối ưu thêm: ưu tiên hiện số AQI trước, chỉ tải biểu đồ khi cuộn tới. Bản này đang chạy trên production (đã đối chiếu ngày 24/12).
{{% /notice %}}

#### Hiệu năng sau tối ưu

Bạn cùng nhóm đo bằng Lighthouse 12.8 (chế độ mobile) ngày 23/12/2026, so sánh bản trước và sau tối ưu trên cùng máy, cùng bộ dữ liệu mẫu 34 điểm, mỗi bản ba lượt:

| Chỉ số | Trước | Sau |
|---|---:|---:|
| Điểm hiệu năng | 69/100 | 98/100 |
| Hiển thị nội dung đầu tiên (FCP) | 2,37 giây | 1,47 giây |
| Hiển thị nội dung lớn nhất (LCP) | 3,98 giây | 1,99 giây |
| Tổng thời gian chặn (TBT) | 660 ms | 120 ms |
| Dung lượng tải ban đầu | 431.720 byte | 163.258 byte |
| Số tệp font | 15 | 3 |

Ba lượt sau tối ưu đạt 98, 77 và 98 điểm. Lượt 77 điểm có một tác vụ khoảng 851 ms không rõ nguồn. Đây là số đo trên máy cục bộ, không phải đo qua CloudFront. Nguồn: [UI-SKY-REVIEW.md](https://github.com/thiujt/AWS-Project/blob/main/air-quality-pipeline/docs/UI-SKY-REVIEW.md).

#### Kiểm tra trên AWS Console

Region **Asia Pacific (Sydney)**. Ảnh chụp từ tài khoản AWS của nhóm; Account ID và thông tin liên hệ đã được ẩn.

1. **CloudFront → Distributions** → distribution của stack → **Origins**: origin là web bucket, dùng Origin Access Control.

{{< console file="5.5-cloudfront-origin.png" alt="CloudFront Origins · origin web-s3 dùng bucket S3 và có Origin Access Control" >}}

2. **S3** → web bucket → **Permissions**: Block all public access = On; bucket policy chỉ cho phép CloudFront đọc.

{{< console file="5.5-s3-block-public.png" alt="Amazon S3 Permissions · web bucket bật Block all public access" >}}

3. **CloudFront → Policies → Response headers**: policy có `Content-Security-Policy`.

{{< console file="5.5-csp-policy.png" alt="CloudFront Security headers · policy aqi-pipeline-security-headers cấu hình Content-Security-Policy" >}}

#### Kiểm tra bảo mật phía web

```bash
curl -sI https://<WebsiteUrl>/ | grep -iE "content-security|strict-transport|x-frame"
curl -s -o /dev/null -w "%{http_code}\n" https://<web-bucket>.s3.ap-southeast-2.amazonaws.com/index.html   # 403
curl -s -o /dev/null -w "%{http_code}\n" https://<WebsiteUrl>/raw/air_quality/                          # 403/404
```

![S3 trực tiếp trả 403](/images/5-Workshop/access.png)
