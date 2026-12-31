---
title : "Demo"
date : 2026-12-24
weight : 10
chapter : false
pre : " <b> 5.10. </b> "
---

#### Hệ thống đang chạy

**Link:** [https://d24mmvmp0on6hb.cloudfront.net/](https://d24mmvmp0on6hb.cloudfront.net/)

Stack production `aqi-pipeline` chạy liên tục tại Sydney từ 14/12/2026 và giữ đến hết 31/12/2026 để người chấm mở xem trực tiếp. Sau ngày nộp, nhóm xoá stack bằng `cleanup.mjs` (trang 5.9).

![Dashboard trên CloudFront](/images/5-Workshop/5.4-Publish-and-load-data/dashboard.png)

#### Kiểm tra trên AWS Console

Region **Asia Pacific (Sydney)**. Ảnh chụp từ tài khoản AWS của nhóm; Account ID và thông tin liên hệ đã được ẩn.

1. **CloudWatch → Dashboards → `aqi-pipeline-ops`**: phía vận hành của phần demo, gồm AQI theo giờ, trạng thái alarm và số lượt chạy Lambda.

{{< console file="5.7-ops-dashboard.png" alt="Dashboard aqi-pipeline-ops hiển thị AQI theo giờ, trạng thái cảnh báo, lượt chạy Lambda và tình trạng pipeline. Cảnh báo AQI Hà Nội đang ở trạng thái ALARM tại thời điểm chụp." >}}

#### Kịch bản demo (khoảng 3 phút)

| Bước | Thao tác | Điều cần thấy |
|---|---|---|
| 1 | Mở link CloudFront | Dòng "Cập nhật lúc …" cách hiện tại không quá 1 giờ. Lambda chạy phút thứ 5 mỗi giờ |
| 2 | Nhìn phần đầu trang | Màu nền đổi theo mức AQI của tỉnh đang chọn |
| 3 | Chọn một tỉnh khác trong bảng xếp hạng 34 tỉnh | Cả trang cập nhật, địa chỉ có thêm `?location=` |
| 4 | Sao chép địa chỉ có `?location=`, mở ở tab mới | Trang mở đúng tỉnh đó, dùng được để chia sẻ |
| 5 | Kéo xuống bản đồ | Có quần đảo Hoàng Sa và Trường Sa |
| 6 | Kéo xuống phần lịch sử, đổi biểu đồ 24 giờ / 3 ngày / 7 ngày | Thư viện biểu đồ chỉ tải khi cuộn gần tới phần này |
| 7 | Mở DevTools → Network, tải lại trang | Dữ liệu đến từ một tệp `dashboard.json`; mọi request đều cùng domain (CSP `default-src 'self'`) |
| 8 | Mở trang Giới thiệu | Giải thích nguồn dữ liệu và thang AQI |

#### Video demo của nhóm

Video demo không lời do bạn cùng nhóm quay: **[Xem trên Google Drive](https://drive.google.com/file/d/1bhYf30gYSYFySSt0-tzGt7GnEa_jGYs8/view)**. Bản gốc đưa lên repo ngày 23/12/2026: [demo.mp4](https://github.com/thiujt/AWS-Project/blob/ddb9591e143b94d0f075a0b7a0f035bc6e8b55cb/workshop/demo.mp4)

{{% notice note %}}
Phần dashboard trong video (giao diện Sky, các trạng thái tải/lỗi/dữ liệu cũ, bản đồ) là phần tôi thiết kế và hoàn thiện (trang 5.5).
{{% /notice %}}
