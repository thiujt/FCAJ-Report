---
title: "Worklog Tuần 3"
date: 2026-12-24
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

**Chủ đề:** Máy chủ ảo: Amazon EC2  
**Thời gian:** 25/10/2026 – 31/10/2026

### Mục tiêu tuần 3

* Nắm các thành phần của EC2.
* Chạy được web server trên EC2 và biết khi nào không nên dùng EC2.

**Ngày lên văn phòng FCAJ:** 27/10 (Thứ 3).

### Công việc trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Thứ 2 | - Instance type, AMI, EBS, key pair | 26/10/2026 | 26/10/2026 | [EC2 instance types](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-types.html) |
| Thứ 3 · **Văn phòng** | - **Thực hành tại văn phòng:** tạo EC2, SSH, gắn EBS volume, Elastic IP | 27/10/2026 | 27/10/2026 | [Launch an instance](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EC2_GetStarted.html) |
| Thứ 4 | - Kết nối bằng Systems Manager Session Manager thay cho mở cổng 22 <br> - User data cài web server, tạo AMI từ instance | 28/10/2026 | 28/10/2026 | [Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html), [EC2 user data](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/user-data.html) |
| Thứ 5–Thứ 6 | - Auto Scaling Group và Application Load Balancer <br> - Dọn tài nguyên lab | 29/10/2026 | 30/10/2026 | [Auto Scaling + ELB](https://docs.aws.amazon.com/autoscaling/ec2/userguide/autoscaling-load-balancer.html) |

### Kết quả đạt được

* Tạo EC2, kết nối bằng SSH và Session Manager.
* Dùng user data cài web server tự động.
* Hiểu chi phí chạy 24/7 của EC2. Đây là lý do dự án sau này không dùng EC2.
