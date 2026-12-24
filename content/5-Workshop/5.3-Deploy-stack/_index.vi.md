---
title : "Triển khai hạ tầng bằng AWS SAM"
date : 2026-12-24
weight : 3
chapter : false
pre : " <b> 5.3. </b> "
---

Tệp `template.yaml` khai báo toàn bộ tài nguyên. Một lần `sam deploy` tạo: 2 bucket S3, Lambda kèm IAM role, lịch Scheduler kèm role riêng, Glue database và bảng, Athena workgroup, CloudFront distribution kèm security headers, SNS topic, 8 alarm và 1 CloudWatch dashboard.

#### Bước 1 · Cấu hình

```bash
cp samconfig.toml.example samconfig.toml
```

| Tham số | Mặc định | Ghi chú |
|---|---|---|
| `AlertEmail` | bắt buộc | Email chung của nhóm, nhận mọi alarm |
| `AqiThreshold` | `150` | Ngưỡng US AQI cho alarm "AQI cao" (mức "Không tốt cho sức khoẻ") |
| `ScheduleState` | `ENABLED` | Đổi thành `DISABLED` khi cần thử alarm Heartbeat |
| `GlueDatabaseName` | `aqi_db` | |
| `ProjectionStartDate` | `2025-01-01` | Ngày sớm nhất Athena dò phân vùng |

`samconfig.toml` nằm trong `.gitignore` vì chứa email thật.

#### Bước 2 · Kiểm tra template và build

```bash
sam validate --lint
sam build
```

![sam validate và sam build](/images/5-Workshop/5.3-Deploy-stack/sam-build.png)

#### Bước 3 · Deploy và đọc kỹ change set

```bash
sam deploy
```

Đọc change set trước khi gõ `y`. Ở lần tạo mới, mọi dòng đều là `Add`. Ở các lần cập nhật sau, chú ý cột **Replacement**: `True` nghĩa là tài nguyên bị xoá và tạo lại. Với bucket hay CloudFront, điều đó có thể làm mất dữ liệu hoặc đổi URL.

![Change set](/images/5-Workshop/5.3-Deploy-stack/changeset.png)

Lần đầu mất khoảng 5–15 phút, chủ yếu là chờ CloudFront. Stack của nhóm đạt `CREATE_COMPLETE` ngày 14/12/2026.

![Outputs của stack](/images/5-Workshop/5.3-Deploy-stack/outputs.png)

Ghi lại ba output: `WebsiteUrl`, `IngestFunctionName`, `OpsDashboardUrl`.

![Stack trên CloudFormation](/images/5-Workshop/5.3-Deploy-stack/cloudformation.png)

#### Bước 4 · Xác nhận email SNS

Mở email "AWS Notification - Subscription Confirmation" và bấm **Confirm subscription**. Nếu bỏ qua bước này, alarm vẫn đổi trạng thái nhưng không ai nhận được email.

![Xác nhận SNS](/images/5-Workshop/5.3-Deploy-stack/sns-confirm.png)

{{% notice info %}}
**Quy tắc giữ lượt.** Nhóm chỉ có một stack dùng chung. Trước khi chạy `sam deploy`, thành viên phải ghi tên mình vào mục "Lượt hiện tại" trong `PROJECT-STATUS.md` trên nhánh chính. Tôi đặt quy tắc này ngày 04/12 để hai người không deploy hai bản template khác nhau đè lên nhau.
{{% /notice %}}

#### Kiểm tra trên AWS Console

Region **Asia Pacific (Sydney)**. Ảnh chụp từ tài khoản AWS của nhóm, đã che Account ID.

1. **CloudFormation → Stacks**: stack `aqi-pipeline` ở trạng thái `CREATE_COMPLETE` hoặc `UPDATE_COMPLETE`.

{{< console file="5.3-cfn-stack.png" alt="CloudFormation → Stacks" >}}

2. Stack `aqi-pipeline` → tab **Resources**: 26 tài nguyên, tất cả `CREATE_COMPLETE`.

{{< console file="5.3-cfn-resources.png" alt="Stack aqi-pipeline → tab Resources" >}}

3. Tab **Outputs**: link CloudFront và tên các bucket.

{{< console file="5.3-cfn-outputs.png" alt="Tab Outputs" >}}

4. **SNS → Topics** → topic của stack → **Subscriptions**: email ở trạng thái `Confirmed`.

{{< console file="5.3-sns-confirmed.png" alt="SNS → Topics → topic của stack → Subscriptions" >}}

