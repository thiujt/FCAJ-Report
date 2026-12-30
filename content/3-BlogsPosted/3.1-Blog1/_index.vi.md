---
title: "Blog 1"
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# Xây dựng pipeline chất lượng không khí cho 34 tỉnh, thành trên AWS

**Nguyễn Tuấn Hùng** · [ĐIỀN ngày đăng] · [Bài đăng trên AWS Study Group]([ĐIỀN link])

### Tóm tắt

Bài đăng ghi lại cách nhóm triển khai stack `aqi-pipeline` gồm 26 tài nguyên bằng AWS SAM, kiểm tra sau triển khai, đối chiếu chi phí thực tế với dự toán và xác nhận stack QA đã được dọn.

### Nội dung chính

- Đặt Budget 10 USD và dùng thông tin đăng nhập ngắn hạn trước khi deploy.
- `sam deploy` một lệnh: 34 điểm mỗi lượt, backfill 3.060 phân vùng.
- Kiểm chứng: SNS, email ALARM/OK, bucket trả 403, Lambda làm sai bị `AccessDenied`; ca phá hệ thống chạy trên stack QA riêng.
- Cost Explorer ghi 0,06514 USD trước credits cho toàn tài khoản trong 7 ngày UTC từ 15 đến 21/12. Dự toán 7,19 USD là kịch bản 30 ngày cho 34 điểm gồm một đợt backfill.
- Dọn stack QA và kiểm tra CloudFormation báo `DELETE_COMPLETE`.

### Hình ảnh minh họa

![Quy trình deploy, kiểm chứng, chi phí và dọn dẹp](/images/3-Blog/blog1-diagram.png)

### Minh chứng bài đăng

<!-- Thêm ảnh chụp bài đăng của bạn rồi bỏ dấu chú thích: ![Ảnh chụp bài Facebook về pipeline chất lượng không khí cho 34 tỉnh, thành](/images/3-Blog/facebook-post-01-pipeline.png) -->

### Tài liệu tham khảo

- [AWS SAM CLI `sam deploy`](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/sam-cli-command-reference-sam-deploy.html)
- [AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html)
- [AWS Cost Explorer](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html)
