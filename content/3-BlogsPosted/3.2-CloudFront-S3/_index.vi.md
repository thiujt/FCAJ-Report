---
title: "Blog 2"
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# Đưa dashboard lên Amazon CloudFront với bucket S3 riêng tư

**Nguyễn Tuấn Hưng** · [ĐIỀN ngày đăng] · [Bài đăng trên AWS Study Group]([ĐIỀN link])

### Tóm tắt

Bài viết trình bày cách nhóm giữ bucket S3 ở chế độ riêng tư khi phục vụ dashboard công khai qua CloudFront. Nhóm dùng Origin Access Control để CloudFront ký yêu cầu, và bucket policy cấp quyền đọc cho distribution của dự án. Khi kiểm thử, dashboard tải qua HTTPS và truy cập trực tiếp tệp S3 bằng yêu cầu ẩn danh trả về 403.

Bài cũng ghi lại cách nhóm xử lý JavaScript cũ trong cache bằng cách điều chỉnh Cache-Control và làm mới các đường dẫn web cần cập nhật. Đợt đo Lighthouse mobile tại máy dùng cùng dữ liệu mẫu trước và sau khi ưu tiên AQI và dời tải biểu đồ.

### Minh chứng bài đăng

<!-- Thêm ảnh chụp bài đăng của bạn rồi bỏ dấu chú thích: ![Ảnh chụp bài Facebook về CloudFront và bucket S3 riêng tư](/images/3-Blog/facebook-post-02-cloudfront.png) -->

### Tài liệu tham khảo

- [Giới hạn quyền truy cập S3 origin bằng CloudFront OAC](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html)
- [Quản lý thời gian lưu trong cache của CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Expiration.html)
