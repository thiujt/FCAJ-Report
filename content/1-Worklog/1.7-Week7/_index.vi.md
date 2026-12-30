---
title: "Worklog Tuần 7"
date: 2026-12-24
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu tuần 7

* Mô tả hạ tầng bằng mã.
* Phân tích dữ liệu trên S3 bằng Athena.

**Ngày lên văn phòng FCAJ:** 25/11 (Thứ 4) và 27/11 (Thứ 6).

### Công việc trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Thứ 4 · **Văn phòng** | - CloudFormation: stack, parameter, output, change set | 25/11/2026 | 25/11/2026 | [CloudFormation stacks](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/stacks.html) |
| Thứ 5 | - AWS SAM: `sam build`, `sam deploy`, `sam delete` | 26/11/2026 | 26/11/2026 | [SAM CLI](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/using-sam-cli.html) |
| Thứ 6 · **Văn phòng** | - Glue Data Catalog, Athena, partition, workgroup <br> - **Thực hành:** bảng Athena trên dữ liệu JSON trong S3 <br> - Gặp bạn cùng nhóm, bàn sơ bộ đề tài dự án cuối kỳ | 27/11/2026 | 27/11/2026 | [Athena partition projection](https://docs.aws.amazon.com/athena/latest/ug/partition-projection.html) |
| Thứ 2 | - AWS Well-Architected Framework (6 trụ cột), AWS Pricing Calculator | 30/11/2026 | 30/11/2026 | [Well-Architected](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html), [Pricing Calculator](https://calculator.aws/) |
| Thứ 3 | - Git và GitHub cho nhóm: branch, Pull Request, review <br> - Họp nhóm, đề xuất ý tưởng dự án (Website Health Monitor, Air Quality Pipeline…) | 01/12/2026 | 01/12/2026 | [GitHub pull requests](https://docs.github.com/en/pull-requests) |

### Kết quả đạt được

* Dùng CloudFormation/SAM build, deploy, delete cho ứng dụng Lambda + S3.
* Chạy truy vấn Athena trên dữ liệu S3, hiểu cách tính tiền theo lượng dữ liệu quét.
* Dùng AWS Pricing Calculator ước tính một kiến trúc.
