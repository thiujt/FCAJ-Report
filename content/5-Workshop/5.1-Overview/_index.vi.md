---
title : "Tổng quan và kiến trúc"
date : 2026-12-24
weight : 1
chapter : false
pre : " <b> 5.1. </b> "
---

#### Hệ thống trả lời câu hỏi gì

+ **Ngay lúc này:** AQI ở tỉnh tôi là bao nhiêu, thuộc mức nào, tỉnh nào đang cao nhất cả nước?
+ **Vài ngày gần đây:** AQI và PM2.5 thay đổi theo giờ ra sao, giờ nào trong ngày thường cao nhất?
+ **Dài hạn:** trong 90 ngày, mỗi tỉnh có bao nhiêu ngày PM2.5 trung bình vượt khuyến cáo WHO (15 µg/m³)?

Hai câu đầu do dashboard trả lời. Câu thứ ba chạy bằng SQL trên Athena.

Nguồn dữ liệu là [Open-Meteo Air Quality API](https://open-meteo.com/en/docs/air-quality-api), một API miễn phí trả về **kết quả mô hình CAMS** của châu Âu. Vì đây là dữ liệu mô hình, số liệu có thể khác với trạm quan trắc gần nhà. Mỗi tỉnh dùng một toạ độ đại diện, thường là trung tâm hành chính.

#### Sơ đồ kiến trúc

![Kiến trúc hệ thống 34 điểm tại Sydney](/images/5-Workshop/5.1-Workshop-overview/architecture.png)

Tệp gốc: [architecture.drawio](/images/5-Workshop/5.1-Workshop-overview/architecture.drawio) · [architecture.xml](/images/5-Workshop/5.1-Workshop-overview/architecture.xml)

| Bước | Diễn ra ở đâu | Việc xảy ra |
|---|---|---|
| ① | EventBridge Scheduler | Phút 05 mỗi giờ (giờ Việt Nam) gọi Lambda với `{"mode":"hourly"}` |
| ② | Lambda ↔ Open-Meteo | Lấy số liệu 34 điểm theo 5 đợt, mỗi đợt tối đa 8 điểm song song |
| ③ | Lambda → S3 data bucket | Ghi lại trọn ngày hôm qua và hôm nay của từng điểm dưới dạng JSON Lines |
| ④ | Lambda → S3 web bucket | Ghi một tệp `data/dashboard.json` chứa số liệu 7 ngày của cả 34 điểm |
| ⑤ | CloudFront → trình duyệt | Phục vụ HTML/CSS/JS và tệp JSON qua HTTPS. Bucket không mở công khai |
| — | Athena + Glue | Đọc thẳng data bucket bằng SQL |
| — | CloudWatch + SNS | Nhận log và metric, bật alarm, gửi email |

#### Kiểm tra trên AWS Console

Region **Asia Pacific (Sydney)**. Ảnh chụp từ tài khoản AWS của nhóm; Account ID và thông tin liên hệ đã được ẩn.

1. **CloudFormation → Stacks → `aqi-pipeline` → Resources**: 26 tài nguyên trong sơ đồ trên đều do một stack SAM tạo ra.

{{< console file="5.3-cfn-resources.png" alt="CloudFormation Resources · stack aqi-pipeline có 26 tài nguyên" >}}

#### Dữ liệu được tổ chức thế nào

```text
raw/air_quality/city=hanoi/dt=2026-12-20/data.jsonl   ← 24 dòng, mỗi dòng một giờ
raw/air_quality/city=hanoi/dt=2026-12-21/data.jsonl
...
data/dashboard.json                                    ← web bucket, ghi đè mỗi giờ
```

Mỗi lượt chạy ghi đè **cả ngày** thay vì nối thêm một dòng. Chạy lại bao nhiêu lần cũng không bị trùng dữ liệu. Nếu một giờ bị lỡ, lượt sau tự lấp chỗ trống. Cách đặt tên `city=`/`dt=` để Athena dùng partition projection ở trang 5.6.

#### Vai trò của tôi trong dự án

| Hạng mục | Việc tôi làm |
|---|---|
| Điều phối | Chủ repo. Duyệt Phase 1 và cho phép deploy. Đặt quy tắc **giữ lượt** để chỉ một người thao tác lên stack. Review và merge các PR #3–#5, gom các nhánh vào `integration/phase-7` |
| Dashboard | Thiết kế lại giao diện hai lần (04/12 và giao diện "Sky" 08/12). Thêm quần đảo Hoàng Sa, Trường Sa lên bản đồ |
| Giám sát | Tìm nguyên nhân alarm Heartbeat báo trễ 4 giờ và viết lại rule (trang 5.7) |
| Tài liệu | Viết bản Workshop song ngữ đầu tiên và vẽ lại sơ đồ kiến trúc theo stack 34 điểm |

Phần triển khai lên AWS và kiểm chứng trên tài khoản thật do bạn cùng nhóm đang giữ lượt deploy thực hiện. Workshop ghi lại kết quả đó.
