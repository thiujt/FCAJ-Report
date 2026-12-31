---
title: "Worklog Tuần 8"
date: 2026-12-24
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

**Chủ đề:** Dự án: chọn đề tài, Master Plan và duyệt Phase 1  
**Thời gian:** 29/11/2026 – 05/12/2026

### Mục tiêu tuần 8

* Chọn đề tài dự án cuối kỳ và chốt thiết kế.
* Dựng repo nhóm, duyệt Phase 1 và chuẩn bị deploy.

**Ngày lên văn phòng FCAJ:** 02/12 (Thứ 4), 04/12 (Thứ 6).

### Công việc trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Thứ 2 | - Họp nhóm online, đề xuất ý tưởng dự án (Website Health Monitor, Air Quality Pipeline…) | 30/11/2026 | 30/11/2026 | [AWS Architecture Center](https://aws.amazon.com/architecture/) |
| Thứ 3 | - Tìm hiểu Open-Meteo Air Quality API và dữ liệu CAMS cho các tỉnh, thành Việt Nam | 01/12/2026 | 01/12/2026 | <https://open-meteo.com/en/docs/air-quality-api> |
| Thứ 4 · **Văn phòng** | - Họp nhóm tại văn phòng, chọn **Air Quality Pipeline** vì ít dịch vụ mà vẫn đủ ingest, phân tích, web và giám sát (bản Website Health Monitor quá lớn) | 02/12/2026 | 02/12/2026 | [Serverless on AWS](https://aws.amazon.com/serverless/) |
| Thứ 5 | - Chốt Master Plan v2.2: Node.js 22, S3 + CloudFront, không EC2, không API Gateway | 03/12/2026 | 03/12/2026 | [AWS Pricing Calculator](https://calculator.aws/) |
| Thứ 6 · **Văn phòng** | - Tạo repo nhóm `thiujt/AWS-Project`, nhận bàn giao mã nguồn (PR #1) <br> - Thiết kế lại dashboard lần 1, viết bản Workshop song ngữ đầu tiên <br> - Review PR #2, duyệt Phase 1, cho phép deploy <br> - Đặt quy tắc **giữ lượt deploy** | 04/12/2026 | 04/12/2026 | [PROJECT-STATUS.md](https://github.com/thiujt/AWS-Project/blob/74e0e289eb95a450b10724e4b44c9e4d4aeff4c9/air-quality-pipeline/PROJECT-STATUS.md), [PR #1](https://github.com/thiujt/AWS-Project/pull/1), [PR #2](https://github.com/thiujt/AWS-Project/pull/2) |

### Kết quả đạt được

* Có Master Plan v2.2 với dự toán 6,21 USD/tháng.
* Phase 1 được duyệt; `sam validate` và `sam build` đạt.
* Repo nhóm có quy trình giữ lượt khi dùng chung một stack AWS.
