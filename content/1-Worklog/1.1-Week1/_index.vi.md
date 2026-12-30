---
title: "Worklog Tuần 1"
date: 2026-12-24
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

### Mục tiêu tuần 1

* Làm quen với nhóm và cách làm việc của FCAJ.
* Hiểu hạ tầng toàn cầu của AWS và thiết lập tài khoản an toàn ngay từ đầu.

Tuần này học online theo lộ trình FCAJ, chưa có buổi lên văn phòng.

### Công việc trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Thứ 4 | - Ngày đầu: làm quen thành viên FCAJ, đọc nội quy chương trình <br> - Tìm hiểu Region, Availability Zone, Edge Location | 14/10/2026 | 14/10/2026 | [FCAJ](https://cloudjourney.awsstudygroup.com/), [Global Infrastructure](https://aws.amazon.com/about-aws/global-infrastructure/) |
| Thứ 5–Thứ 6 | - Tạo tài khoản AWS, bật MFA cho root <br> - IAM: user, group, role, policy và nguyên tắc quyền tối thiểu | 15/10/2026 | 16/10/2026 | [IAM best practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) |
| Thứ 2 | - Cài AWS CLI v2, cấu hình profile <br> - **Thực hành:** `aws sts get-caller-identity`, `aws s3 ls`, `aws iam list-users` | 19/10/2026 | 19/10/2026 | [AWS CLI configure](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-configure.html) |
| Thứ 3 | - Billing, Free Tier, Cost Explorer <br> - **Thực hành:** tạo AWS Budget có cảnh báo email | 20/10/2026 | 20/10/2026 | [AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html) |

### Kết quả đạt được

* Tài khoản AWS bật MFA, có IAM user riêng, không dùng root cho việc hằng ngày.
* AWS CLI cấu hình xong, chạy được các lệnh cơ bản.
* AWS Budget gửi cảnh báo chi phí qua email.
