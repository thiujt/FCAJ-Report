---
title : "Phân tích bằng Athena"
date : 2026-12-24
weight : 6
chapter : false
pre : " <b> 5.6. </b> "
---

Dashboard chỉ giữ 7 ngày. Câu hỏi dài hạn được trả lời bằng SQL chạy thẳng trên các tệp JSON Lines trong S3.

#### Vì sao không cần Glue crawler

Bảng `aqi_db.air_quality_hourly` khai báo **partition projection**: Athena tự suy ra danh sách phân vùng `city=…/dt=…` từ cấu hình bảng (danh sách 34 mã `city` và khoảng ngày từ `ProjectionStartDate`). Thêm một ngày mới không cần chạy crawler hay `MSCK REPAIR TABLE`.

#### Workgroup có giới hạn

Chọn workgroup **`aqi-pipeline-wg`** trong Query editor:

+ Kết quả luôn ghi vào `athena-results/` của data bucket, mã hoá SSE-S3, tự xoá sau 7 ngày.
+ **Mỗi truy vấn quét tối đa 10 MB.** Vượt mức này Athena huỷ truy vấn, nên không thể vô tình quét cả bucket.

![Workgroup và bảng](/images/5-Workshop/5.5-Query-with-Athena/workgroup.png)

#### Bảy truy vấn mẫu

Các tệp nằm trong `athena/queries/`:

| Tệp | Câu hỏi |
|---|---|
| `q1_latest_by_city.sql` | AQI mới nhất của từng điểm |
| `q2_hourly_pattern.sql` | Giờ nào trong ngày PM2.5 cao nhất |
| `q3_city_ranking.sql` | Xếp hạng theo PM2.5 trung bình |
| `q4_weekday_vs_weekend.sql` | Ngày thường so với cuối tuần |
| `q5_who_days.sql` | Số ngày PM2.5 trung bình 24 giờ vượt 15 µg/m³ |
| `q6_daily_trend.sql` | Xu hướng theo ngày |
| `q7_completeness.sql` | Mỗi ngày có đủ 24 giờ không |

![Kết quả Q1](/images/5-Workshop/5.5-Query-with-Athena/q1.png)

![Kết quả Q5](/images/5-Workshop/5.5-Query-with-Athena/q5.png)

#### Chạy được dưới giới hạn 10 MB

Trên AWS, Q2 và Q3 mỗi câu quét **8.250.144 byte**, nằm dưới giới hạn. Với 34 điểm × 90 ngày, Q4–Q6 đọc khoảng 24 MB nên bị huỷ. Cách xử lý là chạy theo nhóm tối đa 8 điểm rồi ghép kết quả:

```sql
WHERE city IN ('hanoi', 'hcm', 'danang', 'haiphong', 'cantho', 'hue', 'cao_bang', 'tuyen_quang')
  AND dt >= date_format(current_date - INTERVAL '90' DAY, '%Y-%m-%d')
```

Luôn lọc theo `dt` (và `city` nếu được). Truy vấn một ngày của Hà Nội quét khoảng 8 KB, còn lấy toàn bộ lịch sử Hà Nội quét khoảng 716 KB. Đây là ca kiểm thử T09.

![Một kết quả phân tích](/images/5-Workshop/analysis.png)

#### Kiểm tra trên AWS Console

Region **Asia Pacific (Sydney)**. Ảnh chụp từ tài khoản AWS của nhóm; Account ID và thông tin liên hệ đã được ẩn.

1. **Athena → Query editor**: chạy một truy vấn mẫu, thấy kết quả và dòng **Data scanned**.

{{< console file="5.6-athena-q6-sql.png" alt="Câu SQL Q6 lọc dữ liệu Tuyên Quang và Vĩnh Long, rồi tính AQI tối đa và PM2.5 trung bình theo ngày" >}}

{{< console file="5.6-athena-query.png" alt="Kết quả lần chạy Q6 trong ảnh Console · Completed, 184 dòng, Athena hiển thị 1,39 MB dữ liệu quét" >}}

2. **Athena → Workgroups** → workgroup của dự án: giới hạn dữ liệu quét 10 MB mỗi truy vấn.

{{< console file="5.6-athena-workgroup.png" alt="Athena Execution controls của aqi-pipeline-wg hiển thị Data scanned limit ở mức 10 MB mỗi truy vấn" >}}

3. **Glue → Data Catalog → Tables** → bảng dữ liệu: phần **Table properties** có các khoá `projection.*`.

{{< console file="5.6-glue-table.png" alt="AWS Glue Table properties của air_quality_hourly hiển thị projection.enabled = true, các khóa city và dt, cùng mẫu đường dẫn S3" >}}

