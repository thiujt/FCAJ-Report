# Ảnh AWS Console cần chụp cho Workshop (phần chung của nhóm)

Barem FCAJ trừ **0,3 điểm cho mỗi phần Workshop thiếu ảnh AWS Console**. Ảnh hiện có trong Workshop là kết quả lệnh CLI/API, chưa có ảnh Console. Stack `aqi-pipeline` chạy trên tài khoản AWS của bạn, nên nhờ bạn chụp 22 màn hình dưới đây **trước khi xoá stack ngày 31/12**. Bộ ảnh dùng chung cho Workshop của cả hai người.

## Cách chụp

1. Đăng nhập AWS Console, chọn Region **Asia Pacific (Sydney)**.
2. Mở đúng màn hình trong bảng, nhấn **Win + Shift + S**, chụp cả thanh dịch vụ AWS phía trên để thấy rõ đây là Console.
3. **Che Account ID** (góc phải trên), email và mọi ARN có số tài khoản: dán vào Paint, tô một khối màu đè lên, lưu PNG.
4. Đặt **đúng tên file** trong bảng.
5. Đưa ảnh lên repo nhóm `thiujt/AWS-Project`, thư mục `workshop/static/images/5-Workshop/console/` (nhánh riêng rồi mở PR), hoặc gửi thẳng cả thư mục cho Hùng.

Trong báo cáo của Hùng, mỗi trang Workshop đã có sẵn mục "Kiểm tra trên AWS Console". Ảnh sẽ tự hiện ra khi file được đặt vào `static/images/5-Workshop/console/` với đúng tên.

## Danh sách

| # | Trang | Tên file | Màn hình |
|---|---|---|---|
| 1 | 5.2 | `5.2-budget.png` | Billing and Cost Management → Budgets → budget 10 USD, mức đã dùng, ngưỡng 5 và 10 USD |
| 2 | 5.3 | `5.3-cfn-stack.png` | CloudFormation → Stacks → `aqi-pipeline`, trạng thái `CREATE_COMPLETE`/`UPDATE_COMPLETE` |
| 3 | 5.3 | `5.3-cfn-resources.png` | Stack `aqi-pipeline` → tab Resources (26 tài nguyên) |
| 4 | 5.3 | `5.3-cfn-outputs.png` | Stack `aqi-pipeline` → tab Outputs |
| 5 | 5.3 | `5.3-sns-confirmed.png` | SNS → Topics → topic của stack → Subscriptions, email `Confirmed` |
| 6 | 5.4 | `5.4-lambda.png` | Lambda → hàm ingest → Configuration (Node.js 22, arm64, 256 MB, timeout 120 giây) |
| 7 | 5.4 | `5.4-scheduler.png` | EventBridge → Scheduler → Schedules → `cron(5 * * * ? *)`, `Asia/Ho_Chi_Minh`, Enabled |
| 8 | 5.4 | `5.4-s3-raw.png` | S3 → data bucket → `raw/` có các thư mục `city=…/dt=…` |
| 9 | 5.5 | `5.5-cloudfront-origin.png` | CloudFront → distribution của stack → tab Origins (web bucket + Origin Access Control) |
| 10 | 5.5 | `5.5-s3-block-public.png` | S3 → web bucket → Permissions: Block all public access = On, bucket policy chỉ cho CloudFront |
| 11 | 5.5 | `5.5-csp-policy.png` | CloudFront → Policies → Response headers → policy có Content-Security-Policy |
| 12 | 5.6 | `5.6-athena-query.png` | Athena → Query editor → một truy vấn mẫu, thấy kết quả và "Data scanned" |
| 13 | 5.6 | `5.6-athena-workgroup.png` | Athena → Workgroups → workgroup của dự án, giới hạn 10 MB mỗi truy vấn |
| 14 | 5.6 | `5.6-glue-table.png` | Glue → Data Catalog → Tables → bảng dữ liệu, Table properties có `projection.*` |
| 15 | 5.7 | `5.7-alarms.png` | CloudWatch → Alarms → 8 alarm của stack |
| 16 | 5.7 | `5.7-ops-dashboard.png` | CloudWatch → Dashboards → dashboard vận hành của stack |
| 17 | 5.7 | `5.7-logs.png` | CloudWatch → Log groups → log Lambda, một lượt chạy thành công |
| 18 | 5.7 | `5.7-heartbeat.png` | Alarm Heartbeat → biểu đồ và metric math `FILL(age,181)` |
| 19 | 5.8 | `5.8-cost-explorer.png` | Billing and Cost Management → Cost Explorer → chi phí theo ngày 15–21/12/2026 |
| 20 | 5.8 | `5.8-pricing-calculator.png` | Pricing Calculator → Saved estimates → `FCAJ-AQI-Pipeline-Sydney-Phase-0` |
| 21 | 5.9 | `5.9-cfn-deleted.png` | CloudFormation → Stacks, bộ lọc Deleted → stack QA `DELETE_COMPLETE` |
| 22 | 5.9 | `5.9-cfn-deleted-prod.png` | (Sau khi xoá production ngày 31/12) CloudFormation, bộ lọc Deleted → `aqi-pipeline` `DELETE_COMPLETE` |
