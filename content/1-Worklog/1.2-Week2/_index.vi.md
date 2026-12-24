---
title: "Worklog Tuần 2"
date: 2026-12-24
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Mục tiêu tuần 2 (29/10/2026 – 04/11/2026)

* Hiểu cách AWS tổ chức mạng riêng.
* Chạy được máy chủ trên EC2 và biết khi nào không nên dùng EC2.

### Công việc trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Thứ 5–Thứ 6 | - VPC, CIDR, subnet, route table <br> - **Thực hành:** VPC có subnet public/private trên 2 AZ, Internet Gateway, NAT Gateway | 29/10/2026 | 30/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| Thứ 2 | - Security Group và Network ACL, VPC endpoint cho S3 | 02/11/2026 | 02/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| Thứ 3–Thứ 4 | - EC2: instance type, AMI, EBS, Elastic IP <br> - **Thực hành:** tạo EC2, kết nối bằng Session Manager, user data cài web server <br> - Dọn NAT Gateway, EC2, Elastic IP sau lab | 03/11/2026 | 04/11/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Kết quả đạt được

* Dựng VPC 2 AZ với subnet public/private, Internet Gateway, NAT Gateway.
* Tạo EC2, kết nối bằng Session Manager, cài web server bằng user data.
* Hiểu chi phí chạy 24/7 của EC2 và NAT Gateway. Đây là lý do dự án sau này không dùng EC2.
