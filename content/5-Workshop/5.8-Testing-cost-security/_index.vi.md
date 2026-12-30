---
title : "Kiểm thử, chi phí và bảo mật"
date : 2026-12-24
weight : 8
chapter : false
pre : " <b> 5.8. </b> "
---

#### Ma trận kiểm thử T01–T20

Kế hoạch có 20 ca. Ca nào cần phá hệ thống (tắt lịch, làm hỏng API, thử quyền IAM) thì chạy trên **stack QA riêng** rồi xoá. Stack production không bị đụng tới.

| Nhóm | Ca | Kết quả |
|---|---|---|
| Thu thập | T01–T02 chạy theo lịch và chạy lặp cùng giờ | Đạt · không trùng giờ, khoá S3 ổn định |
| Lỗi nguồn | T03 cả 34 điểm lỗi · T04 một điểm lỗi | Đạt · giữ nguyên dashboard cũ, alarm lỗi gửi email · 33 điểm còn lại vẫn ghi |
| Dữ liệu | T05–T06 phản hồi sai định dạng, giờ tương lai | Đạt (unit test) |
| Backfill | T07 hợp lệ · T08 đầu vào sai | Đạt · 3.060 phân vùng · từ chối và ghi log lý do |
| Athena | T09 partition pruning · T10 workgroup | Đạt |
| Giám sát | T11 Heartbeat · T12 AQI cao | Lần đầu **không đạt** (trễ 4 giờ). Đạt sau khi sửa (trang 5.7) · Đạt |
| Quyền | T13 Lambda thử đọc raw, xoá, ghi `index.html` | Đạt · `AccessDenied` |
| Web | T14–T16 S3 trực tiếp, raw qua CloudFront, HTTP | Đạt · 403 và chuyển hướng 301 sang HTTPS |
| Giao diện | T17 mức AQI · T18 dữ liệu cũ · T19 JSON lỗi · T20 mobile 375 px và dựng lại stack | Đạt |

{{% notice note %}}
Ghi cả ca không đạt vào báo cáo. T11 là ca có giá trị nhất: nếu chỉ thử bằng `set-alarm-state`, nhóm đã không phát hiện ra alarm báo trễ.
{{% /notice %}}

#### Tự kiểm tra bằng lệnh

Ngoài giao diện web, có thể kiểm tra hệ thống bằng `curl` (chạy được trong Git Bash):

```bash
# 1. Header bảo mật và cache của trang
curl -sI https://d24mmvmp0on6hb.cloudfront.net/ | grep -iE "content-security-policy|strict-transport|x-frame-options|cache-control"

# 2. Dữ liệu mới nhất: thời điểm tạo và số điểm
curl -s https://d24mmvmp0on6hb.cloudfront.net/data/dashboard.json | node -e "let s='';process.stdin.on('data',d=>s+=d).on('end',()=>{const j=JSON.parse(s);console.log(j.generatedAt,j.cities.length)})"

# 3. Đường dẫn không có trong web bucket
curl -s -o /dev/null -w "%{http_code}\n" https://d24mmvmp0on6hb.cloudfront.net/raw/
```

| Lệnh | Kết quả mong đợi | Kết quả ngày 24/12/2026 |
|---|---|---|
| 1 | Có CSP `default-src 'self'`, HSTS, `X-Frame-Options: DENY`, HTML cache 60 giây | Đủ cả bốn header, `Cache-Control: public, max-age=60` |
| 2 | `generatedAt` cách hiện tại dưới 1 giờ, 34 điểm | `2026-12-24T04:05:44Z 34` |
| 3 | `403`: bucket không cho liệt kê hay đọc tệp ngoài website | `403` |

Dữ liệu thô kiểm tra trên S3 (trang 5.4) và bằng truy vấn Athena (trang 5.6). Log và metric của từng lượt chạy xem ở CloudWatch (trang 5.7).

#### Chi phí: dự toán so với thực tế

![AWS Pricing Calculator](/images/5-Workshop/5.7-Cost-and-security/pricing-calculator.png)

| | Giá trị |
|---|---:|
| Dự toán 30 ngày, 34 điểm, giá niêm yết | ≈ 7,19 USD |
| Quy ra 7 ngày | ≈ 1,68 USD |
| **Cost Explorer 15–21/12 (UTC), toàn tài khoản, trước credits** | **0,06514 USD** |
| Sau credits | 0,00 USD |
| AWS Budget luỹ kế tháng tại ngày 23/12 | 0,184 USD / 10 USD |

![Cost Explorer](/images/5-Workshop/5.7-Cost-and-security/billing.png)

Số thực tế thấp hơn nhiều so với dự toán, vì dự toán dùng giá niêm yết với tải giả định. Số đo là số của cả tài khoản (gồm cả stack QA), nên chưa tách được riêng cho từng stack. Trong dự toán, khoản lớn nhất là CloudWatch (khoảng 96%). Muốn cắt chi phí thì bỏ CloudWatch dashboard trước, giữ lại các alarm.

#### Kiểm tra trên AWS Console

Region **Asia Pacific (Sydney)**. Ảnh chụp từ tài khoản AWS của nhóm; Account ID và thông tin liên hệ đã được ẩn.

1. **Billing and Cost Management → Cost Explorer**: chi phí theo ngày 15–21/12/2026.

{{< console file="5.8-cost-explorer.png" alt="Bảng Cost Explorer theo ngày cho giai đoạn 15–21/12/2026 UTC, toàn tài khoản, đã loại Credit. Console làm tròn tổng chi phí thành 0,07 USD." >}}

2. **Pricing Calculator → Saved estimates**: estimate `FCAJ-AQI-Pipeline-Sydney-Phase-0`.

{{< console file="5.8-pricing-calculator.png" alt="Pricing Calculator → Saved estimates" >}}

#### Tối ưu chi phí

| Cách làm | Tác dụng |
|---|---|
| Serverless, trả theo lượt dùng | Lambda chỉ chạy vài giây mỗi giờ; không có EC2 hay database chạy không tải |
| Lambda Arm64 (Graviton) | Đơn giá theo GB-giây thấp hơn x86 |
| Athena giới hạn 10 MB mỗi truy vấn, dữ liệu phân vùng theo `city`/`dt` | Truy vấn chỉ đọc đúng phân vùng cần, không thể lỡ tay quét lớn |
| S3 Lifecycle: kết quả Athena tự xoá sau 7 ngày | Không tích tụ tệp kết quả |
| CloudWatch Logs giữ 14 ngày | Không trả tiền lưu log cũ |
| CloudFront `PriceClass_200`, cache `dashboard.json` 300 giây | Có edge châu Á mà không dùng nhóm giá đắt nhất; ít request về S3 |
| Tận dụng Free Tier | Lambda, S3, CloudFront và phần lớn CloudWatch nằm trong hạn mức miễn phí ở quy mô này |
| AWS Budget 10 USD, cảnh báo 5 và 10 USD | Biết sớm nếu chi phí tăng |

Nếu cần cắt thêm khi hết Free Tier: bỏ CloudWatch dashboard (3 USD/tháng, gần một nửa dự toán), giữ lại các alarm.

#### Bảo mật

| Nguyên tắc | Áp dụng |
|---|---|
| Quyền tối thiểu | Role Lambda chỉ ghi `raw/air_quality/*`, đọc/ghi đúng `data/dashboard.json` và ghi log của chính nó. Role Scheduler chỉ được invoke đúng một hàm |
| Không có khoá trong mã | Lambda dùng IAM role. CLI dùng thông tin xác thực ngắn hạn |
| S3 private | Block Public Access, SSE-S3, `BucketOwnerEnforced`, policy từ chối request không dùng TLS |
| Web | CloudFront OAC, chỉ HTTPS, CSP `default-src 'self'`, HSTS, `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy` |
| Mạng | Không dùng VPC: không có máy chủ hay database cần mạng riêng. Lambda chỉ gọi ra Open-Meteo qua HTTPS; không tài nguyên nào nhận kết nối trực tiếp từ Internet ngoài CloudFront |
| Chặn chi phí bất ngờ | Budget, Athena 10 MB/truy vấn, log 14 ngày, kết quả Athena 7 ngày |

#### Đối chiếu Well-Architected

| Trụ cột | Điểm chính |
|---|---|
| Operational Excellence | Hạ tầng dạng mã, dashboard vận hành, script deploy/backfill/cleanup |
| Security | Như bảng trên |
| Reliability | Thử lại có timeout, lỗi một điểm không lan rộng, ghi đè cả ngày, Heartbeat |
| Performance Efficiency | Arm64, gọi song song theo đợt, cache tại edge, partition pruning |
| Cost Optimization | Không có máy chạy không tải, giới hạn quét, vòng đời log |
| Sustainability | Chỉ chạy vài giây mỗi giờ, Arm64 |
