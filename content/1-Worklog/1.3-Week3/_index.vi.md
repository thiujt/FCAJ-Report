---
title: "Worklog Tuần 3"
date: 2026-12-24
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Mục tiêu tuần 3

* Nắm các thành phần của EC2.
* Chạy được web server trên EC2 và biết khi nào không nên dùng EC2.

Tuần này tự học online, không lên văn phòng.

### Công việc trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Thứ 4 | - Instance type, AMI, EBS, key pair | 28/10/2026 | 28/10/2026 | [EC2 instance types](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-types.html) |
| Thứ 5–Thứ 6 | - **Thực hành:** tạo EC2, SSH, gắn EBS volume, Elastic IP <br> - Kết nối bằng Systems Manager Session Manager thay cho mở cổng 22 | 29/10/2026 | 30/10/2026 | [Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html) |
| Thứ 2 | - User data cài web server, tạo AMI từ instance | 02/11/2026 | 02/11/2026 | [EC2 user data](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/user-data.html) |
| Thứ 3 | - Auto Scaling Group và Application Load Balancer <br> - Dọn tài nguyên lab | 03/11/2026 | 03/11/2026 | [Auto Scaling + ELB](https://docs.aws.amazon.com/autoscaling/ec2/userguide/autoscaling-load-balancer.html) |

### Kết quả đạt được

* Tạo EC2, kết nối bằng SSH và Session Manager.
* Dùng user data cài web server tự động.
* Hiểu chi phí chạy 24/7 của EC2. Đây là lý do dự án sau này không dùng EC2.
