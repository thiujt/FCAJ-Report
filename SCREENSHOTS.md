# Ảnh AWS Console cần chụp

Barem FCAJ trừ **0,3 điểm cho mỗi phần Workshop thiếu ảnh AWS Console**. Ảnh hiện có trong `static/images/5-Workshop/`
là kết quả lệnh CLI/API dựng thành hình, **không phải ảnh chụp Console**. Chụp các ảnh dưới đây **trước khi xoá stack
(31/12)**, lưu đúng tên file vào `static/images/5-Workshop/console/`, rồi báo để chèn vào trang tương ứng.

* Region: **Asia Pacific (Sydney) ap-southeast-2**, đăng nhập bằng profile/IAM user của dự án.
* **Che Account ID** (góc phải trên) và email cá nhân trước khi lưu.
* Chụp cả khung trình duyệt có thanh dịch vụ AWS để người chấm thấy rõ đó là Console.

| # | Trang | Tên file | Màn hình cần chụp |
|---|---|---|---|
| 1 | 5.2 | `5.2-iam-mfa.png` | IAM → Users → user dùng cho dự án, tab Security credentials có MFA |
| 2 | 5.2 | `5.2-budget.png` | Billing → Budgets → budget 10 USD và mức đã dùng |
| 3 | 5.3 | `5.3-cfn-stack.png` | CloudFormation → Stacks → `aqi-pipeline` trạng thái `CREATE_COMPLETE`/`UPDATE_COMPLETE` |
| 4 | 5.3 | `5.3-cfn-resources.png` | Stack `aqi-pipeline` → tab Resources |
| 5 | 5.3 | `5.3-cfn-outputs.png` | Stack `aqi-pipeline` → tab Outputs (link CloudFront) |
| 6 | 5.3 | `5.3-sns-confirmed.png` | SNS → Topics → topic của stack → Subscriptions trạng thái Confirmed |
| 7 | 5.4 | `5.4-lambda.png` | Lambda → hàm ingest, tab Configuration (Node.js 22, arm64, memory, timeout) |
| 8 | 5.4 | `5.4-scheduler.png` | EventBridge → Scheduler → Schedules → lịch `cron(5 * * * ? *)` múi giờ Asia/Ho_Chi_Minh |
| 9 | 5.4 | `5.4-s3-raw.png` | S3 → data bucket → thư mục `raw/` có các phân vùng `city=`/`dt=` |
| 10 | 5.5 | `5.5-cloudfront-origin.png` | CloudFront → distribution → tab Origins (S3 + Origin Access Control) |
| 11 | 5.5 | `5.5-s3-block-public.png` | S3 → web bucket → Permissions: Block all public access = On, bucket policy chỉ cho CloudFront |
| 12 | 5.5 | `5.5-csp-policy.png` | CloudFront → Policies → Response headers → policy có Content-Security-Policy |
| 13 | 5.6 | `5.6-athena-query.png` | Athena → Query editor → chạy một truy vấn trong workshop, thấy kết quả và "Data scanned" |
| 14 | 5.6 | `5.6-athena-workgroup.png` | Athena → Workgroups → workgroup của dự án, giới hạn 10 MB mỗi truy vấn |
| 15 | 5.6 | `5.6-glue-table.png` | Glue → Tables → bảng dữ liệu, phần Table properties có `projection.*` |
| 16 | 5.7 | `5.7-alarms.png` | CloudWatch → Alarms → danh sách 8 alarm của stack |
| 17 | 5.7 | `5.7-heartbeat.png` | Alarm Heartbeat → biểu đồ và phần metric math `FILL(age,181)` |
| 18 | 5.7 | `5.7-ops-dashboard.png` | CloudWatch → Dashboards → dashboard vận hành của stack |
| 19 | 5.7 | `5.7-logs.png` | CloudWatch → Log groups → log của Lambda, một lượt chạy thành công |
| 20 | 5.8 | `5.8-cost-explorer.png` | Billing → Cost Explorer → chi phí theo ngày 15–21/12 |
| 21 | 5.8 | `5.8-pricing-calculator.png` | Trang estimate đã lưu trên AWS Pricing Calculator |
| 22 | 5.9 | `5.9-cfn-deleted.png` | CloudFormation → Stacks, bộ lọc Deleted → stack QA `DELETE_COMPLETE` |
| 23 | 5.10 | `5.10-dashboard-mobile.png` | (Không bắt buộc) Dashboard mở trên điện thoại |

Sau khi xoá production ngày 31/12 có thể chụp thêm: CloudFormation (Deleted) có `aqi-pipeline`, và Billing trước/sau.
