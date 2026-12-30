---
title : "Thu thập và nạp dữ liệu lịch sử"
date : 2026-12-24
weight : 4
chapter : false
pre : " <b> 5.4. </b> "
---

Lambda `aqi-pipeline-ingest` có hai chế độ: `hourly` (do Scheduler gọi) và `backfill` (do script gọi khi cần nạp lịch sử).

#### Một lượt `hourly` làm những gì

1. Đọc danh sách 34 điểm trong `src/ingest/locations.json`.
2. Gọi Open-Meteo theo từng đợt 8 điểm song song. Mỗi yêu cầu có timeout và được thử lại khi lỗi mạng.
3. Kiểm tra phản hồi: đúng các trường mong đợi, bỏ các giờ nằm trong tương lai.
4. Ghi lại trọn **hôm qua và hôm nay** của mỗi điểm vào data bucket, tức 68 tệp cho 34 điểm.
5. Dựng `data/dashboard.json` (7 ngày, khoảng 290 KB) và ghi vào web bucket với `Cache-Control: max-age=300`.
6. In ra log JSON cho từng điểm và một dòng metric EMF tổng kết.

Một điểm lỗi không làm hỏng cả lượt: điểm đó giữ số liệu cũ và được đánh dấu `stale` trong JSON. Nếu **cả 34 điểm** đều lỗi, Lambda báo lỗi và **không ghi đè** `dashboard.json`, nên người xem vẫn thấy bản tốt gần nhất.

#### Bước 1 · Đưa website lên trước

```bash
node scripts/deploy-web.mjs
```

Script chỉ upload `index.html`, `about.html` và `assets/`, đặt `Content-Type` đúng cho từng loại tệp rồi tạo CloudFront invalidation. Chi tiết về cache ở trang 5.5.

![deploy-web](/images/5-Workshop/5.4-Publish-and-load-data/deploy-web.png)

#### Bước 2 · Nạp 90 ngày lịch sử

```bash
node scripts/backfill.mjs
```

Script chia thành các đợt 30 ngày × 8 điểm, tổng cộng 15 lần gọi Lambda. Ngày cuối là **hôm kia**, vì hôm qua và hôm nay đã có lịch `hourly` lo. Lambda từ chối khoảng ngày đảo ngược, ngày ở tương lai hay khoảng dài quá 92 ngày, và ghi lý do vào log `backfill_rejected`.

![Kết quả backfill](/images/5-Workshop/5.4-Publish-and-load-data/backfill.png)

Kết quả trên AWS: **3.060 phân vùng** (34 điểm × 90 ngày).

#### Bước 3 · Không cần chờ đến phút 05

```bash
aws lambda invoke --function-name aqi-pipeline-ingest \
  --cli-binary-format raw-in-base64-out --payload '{"mode":"hourly"}' \
  --profile fcaj-workshop --region ap-southeast-2 out.json && cat out.json
```

Kết quả đúng: `"citiesOk": 34`, `"citiesFailed": []`, `"filesWritten": 68`.

#### Bước 4 · Kiểm tra S3 và lịch chạy

![Dữ liệu thô trên S3](/images/5-Workshop/5.4-Publish-and-load-data/s3-raw.png)

Lịch `aqi-pipeline-hourly` dùng biểu thức `cron(5 * * * ? *)` với múi giờ `Asia/Ho_Chi_Minh`:

![EventBridge Scheduler](/images/5-Workshop/5.4-Publish-and-load-data/scheduler.png)

Trong đợt chạy thật, CloudWatch ghi nhận **218/218 khung giờ** từ 21:05 ngày 14/12 đến 22:05 ngày 23/12/2026. Lượt nào cũng đủ 34 điểm và 68 tệp.

#### Kiểm tra trên AWS Console

Region **Asia Pacific (Sydney)**. Ảnh chụp từ tài khoản AWS của nhóm; Account ID và thông tin liên hệ đã được ẩn.

1. **Lambda → Functions** → `aqi-pipeline-ingest` → **Configuration → General configuration**: bộ nhớ 256 MB, timeout 2 phút. Runtime Node.js 22 và kiến trúc arm64 khai báo trong template SAM.

{{< console file="5.4-lambda.png" alt="Lambda General configuration · bộ nhớ 256 MB và timeout 2 phút" >}}

2. **EventBridge → Scheduler → Schedules**: biểu thức `cron(5 * * * ? *)`, múi giờ `Asia/Ho_Chi_Minh`, trạng thái Enabled.

{{< console file="5.4-scheduler.png" alt="EventBridge Scheduler · chạy ở phút 05 mỗi giờ theo múi giờ Asia/Ho_Chi_Minh" >}}

3. **S3** → data bucket → `raw/`: các thư mục `city=…/dt=…`.

{{< console file="5.4-s3-raw.png" alt="Amazon S3 · các phân vùng theo ngày trong thư mục city=hanoi/" >}}

