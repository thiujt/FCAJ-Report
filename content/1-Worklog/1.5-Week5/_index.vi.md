---
title: "Worklog Tuần 5"
date: 2026-12-24
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Mục tiêu tuần 5 (19/11/2026 – 25/11/2026)

* Theo dõi ứng dụng đang chạy và nhận cảnh báo khi có sự cố.
* Mô tả hạ tầng bằng mã thay vì bấm tay trên Console.

### Công việc trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Thứ 5–Thứ 6 | - CloudWatch Logs, Logs Insights, metric, Embedded Metric Format <br> - **Thực hành:** alarm gửi email qua SNS, thử bằng `set-alarm-state` <br> - CloudTrail | 19/11/2026 | 20/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| Thứ 2–Thứ 3 | - CloudFormation: stack, parameter, output, change set <br> - **Thực hành:** template tạo S3 bucket và IAM role | 23/11/2026 | 24/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| Thứ 4 | - AWS SAM: `sam build`, `sam deploy`, `sam delete` <br> - Git và GitHub cho nhóm: branch, Pull Request, review | 25/11/2026 | 25/11/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Kết quả đạt được

* Tạo metric, alarm và dashboard CloudWatch, nhận email qua SNS.
* Viết template CloudFormation và đọc change set trước khi deploy.
* Dùng SAM build/deploy/delete cho ứng dụng Lambda + S3.
