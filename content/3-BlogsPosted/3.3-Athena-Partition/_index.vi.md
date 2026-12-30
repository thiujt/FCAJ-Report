---
title: "Blog 3"
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# Truy vấn 90 ngày dữ liệu trên Amazon Athena với giới hạn 10 MiB mỗi lượt

**Nguyễn Tuấn Hùng** · [ĐIỀN ngày đăng] · [Bài đăng trên AWS Study Group]([ĐIỀN link])

### Tóm tắt

Dữ liệu lịch sử của 34 điểm được lưu trên S3 theo hai khóa `city` và `dt`. Bảng AWS Glue dùng partition projection để Athena suy ra vị trí dữ liệu theo địa phương và ngày.

Với các phép phân tích trả kết quả riêng theo địa phương, nhóm giữ khoảng 90 ngày và chia danh mục thành bốn nhóm tám điểm cùng một nhóm hai điểm. Lượt lớn nhất quét 5.738.674 byte, dưới giới hạn 10 MiB của workgroup. Tổng lượng dữ liệu quét vẫn được tính trên cả năm lượt.

### Hình minh họa

![34 điểm trên S3 được chia thành năm nhóm để chạy với giới hạn Athena 10 MiB mỗi truy vấn](/images/3-Blog/blog3-athena.png)

### Minh chứng bài đăng

<!-- Thêm ảnh chụp bài đăng của bạn rồi bỏ dấu chú thích: ![Ảnh chụp bài Facebook về truy vấn 90 ngày dữ liệu bằng Amazon Athena](/images/3-Blog/facebook-post-03-athena.png) -->

### Tài liệu tham khảo

- [Partition projection trong Amazon Athena](https://docs.aws.amazon.com/athena/latest/ug/partition-projection.html)
- [Giới hạn dữ liệu quét của Athena workgroup](https://docs.aws.amazon.com/athena/latest/ug/workgroups-setting-control-limits-cloudwatch.html)
