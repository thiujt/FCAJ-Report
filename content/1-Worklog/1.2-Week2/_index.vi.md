---
title: "Worklog Tuần 2"
date: 2026-12-24
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

**Chủ đề:** Mạng trên AWS: Amazon VPC  
**Thời gian:** 18/10/2026 – 24/10/2026

### Mục tiêu tuần 2

* Hiểu cách AWS tổ chức mạng riêng.
* Tự dựng được một VPC có subnet public và private.

**Ngày lên văn phòng FCAJ:** 22/10 (Thứ 5).

### Công việc trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Thứ 2 | - VPC, CIDR, subnet, route table | 19/10/2026 | 19/10/2026 | [How Amazon VPC works](https://docs.aws.amazon.com/vpc/latest/userguide/how-it-works.html) |
| Thứ 3 | - **Thực hành:** VPC có subnet public/private trên 2 AZ, Internet Gateway | 20/10/2026 | 20/10/2026 | [VPC with public and private subnets](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-example-private-subnets-nat.html) |
| Thứ 4 | - **Thực hành:** thêm NAT Gateway cho subnet private, kiểm tra route table | 21/10/2026 | 21/10/2026 | [NAT gateways](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html) |
| Thứ 5 · **Văn phòng** | - Buổi đầu lên văn phòng FCAJ, làm quen các bạn cùng đợt <br> - Security Group và Network ACL, VPC Flow Logs | 22/10/2026 | 22/10/2026 | [VPC security](https://docs.aws.amazon.com/vpc/latest/userguide/infrastructure-security.html), [Flow Logs](https://docs.aws.amazon.com/vpc/latest/userguide/flow-logs.html) |
| Thứ 6 | - VPC Peering, VPC endpoint (Gateway cho S3) <br> - Dọn tài nguyên lab | 23/10/2026 | 23/10/2026 | [Gateway endpoints for S3](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html) |

### Kết quả đạt được

* Dựng VPC 2 AZ với subnet public/private, Internet Gateway, NAT Gateway.
* Phân biệt Security Group (stateful) và Network ACL (stateless).
* Biết xoá NAT Gateway, Elastic IP sau lab để tránh mất phí.
