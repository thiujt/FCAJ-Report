---
title : "Chuẩn bị môi trường"
date : 2026-12-24
weight : 2
chapter : false
pre : " <b> 5.2. </b> "
---

#### Công cụ

| Công cụ | Phiên bản nhóm dùng | Lệnh kiểm tra |
|---|---|---|
| Git | 2.x | `git --version` |
| Node.js | 22.16.0 | `node --version` |
| AWS CLI | v2 | `aws --version` |
| AWS SAM CLI | 1.x | `sam --version` |

Trên Windows, mọi lệnh trong workshop chạy được bằng Git Bash.

#### Tài khoản và Region

Nhóm dùng chung một tài khoản AWS (của bạn cùng nhóm), Region **Asia Pacific (Sydney) `ap-southeast-2`**, với profile CLI tên `fcaj-workshop` dùng thông tin xác thực ngắn hạn (`aws login`). Kiểm tra đang đứng đúng tài khoản trước mọi thao tác:

```bash
aws sts get-caller-identity --profile fcaj-workshop --region ap-southeast-2
```

![Kiểm tra danh tính AWS](/images/5-Workshop/5.2-Prerequisite/sts-identity.png)

{{% notice warning %}}
Không đưa access key, `.env` hay `samconfig.toml` vào git hoặc ảnh chụp. Che Account ID trước khi đưa ảnh vào báo cáo.
{{% /notice %}}

#### Đặt Budget trước khi tạo bất cứ thứ gì

Budget `fcaj-workshop-monthly` giới hạn **10 USD/tháng**, gửi email khi chi phí thực tế chạm 5 USD và 10 USD.

![AWS Budget](/images/5-Workshop/5.2-Prerequisite/budget.png)

#### Kiểm tra trên AWS Console

Region **Asia Pacific (Sydney)**. Ảnh chụp từ tài khoản AWS của nhóm, đã che Account ID.

1. **Billing and Cost Management → Budgets**: budget 10 USD/tháng, mức đã dùng và hai ngưỡng cảnh báo 5 USD, 10 USD.

{{< console file="5.2-budget.png" alt="Billing and Cost Management → Budgets" >}}

#### Chạy thử hoàn toàn trên máy

```bash
git clone https://github.com/thiujt/AWS-Project.git
cd AWS-Project/air-quality-pipeline
npm test
```

Bộ test không cần mạng hay tài khoản AWS. Tại bản tích hợp cuối, **51/51 test đạt**.

![npm test](/images/5-Workshop/5.2-Prerequisite/npm-test.png)

Muốn xem dashboard với dữ liệu thật trước khi deploy:

```bash
node scripts/dev-server.mjs --live
```

Mở `http://localhost:5173`. Server gọi thẳng Open-Meteo và dựng `dashboard.json` bằng đúng mã nguồn của Lambda. Nhờ đó tôi làm phần giao diện mà không phải chờ stack AWS.

![Dashboard chạy tại máy](/images/5-Workshop/5.2-Prerequisite/local-dashboard.png)
