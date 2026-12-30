---
title : "Giám sát và bài học từ alarm Heartbeat"
date : 2026-12-24
weight : 7
chapter : false
pre : " <b> 5.7. </b> "
---

#### Ba lớp quan sát

**Logs.** Log group `/aws/lambda/aqi-pipeline-ingest` giữ 14 ngày. Mỗi điểm ghi một sự kiện JSON `city_ingested` hoặc `city_failed`. Mỗi lượt kết thúc bằng `run_completed`, nên lọc được ngay trong Logs Insights.

![CloudWatch Logs](/images/5-Workshop/5.6-Monitoring-and-alarms/logs.png)

**Metrics bằng Embedded Metric Format.** Lambda không gọi `PutMetricData`. Nó in một dòng JSON đúng định dạng EMF vào log, và CloudWatch tự tách thành metric. Cách này không cần thêm quyền IAM và không thêm độ trễ cho hàm.

| Metric (namespace `AQIPipeline`) | Ý nghĩa |
|---|---|
| `USAQI` (dimension `City`) | AQI của 5 đô thị lớn: Hà Nội, TP.HCM, Đà Nẵng, Hải Phòng, Cần Thơ |
| `CitiesFailed` | Số điểm lỗi trong lượt chạy |
| `DataAgeMinutes` | Tuổi của giờ dữ liệu mới nhất, tính bằng phút |

Chỉ 5 đô thị có metric `USAQI` riêng. Nhờ vậy, khi mở rộng lên 34 điểm, số custom metric và alarm không tăng.

![Metrics](/images/5-Workshop/5.6-Monitoring-and-alarms/metrics.png)

**Dashboard vận hành** `aqi-pipeline-ops` gom AQI của 5 đô thị, trạng thái alarm, số lần chạy và lỗi của Lambda, độ tươi dữ liệu và log lỗi gần nhất.

![Dashboard vận hành](/images/5-Workshop/5.6-Monitoring-and-alarms/ops-dashboard.png)

#### Tám alarm

| Alarm | Bật khi |
|---|---|
| `aqi-pipeline-aqi-high-<city>` × 5 | AQI vượt `AqiThreshold` trong 2 giờ liên tiếp |
| `aqi-pipeline-lambda-errors` | Lambda trả lỗi |
| `aqi-pipeline-cities-failed` | Có điểm lấy dữ liệu thất bại |
| `aqi-pipeline-heartbeat` | Pipeline lỡ hai lượt chạy liên tiếp |

Mọi alarm gửi email qua SNS cả khi chuyển sang `ALARM` lẫn khi về `OK`.

![Danh sách alarm](/images/5-Workshop/5.6-Monitoring-and-alarms/alarms.png)

![Email ALARM](/images/5-Workshop/5.6-Monitoring-and-alarms/alarm-email.png)

#### Kiểm tra trên AWS Console

Region **Asia Pacific (Sydney)**. Ảnh chụp từ tài khoản AWS của nhóm; Account ID và thông tin liên hệ đã được ẩn.

1. **CloudWatch → Alarms**: tám alarm của stack và trạng thái hiện tại.

{{< console file="5.7-alarms.png" alt="CloudWatch hiển thị 8 cảnh báo của aqi-pipeline đều ở trạng thái OK và đã bật hành động tại thời điểm chụp" >}}

2. **CloudWatch → Dashboards** → dashboard vận hành của stack.

{{< console file="5.7-ops-dashboard.png" alt="Dashboard aqi-pipeline-ops hiển thị AQI theo giờ, trạng thái cảnh báo, lượt chạy Lambda và tình trạng pipeline. Cảnh báo AQI Hà Nội đang ở trạng thái ALARM tại thời điểm chụp." >}}

3. **CloudWatch → Log groups** → log của Lambda: một lượt chạy thành công đủ 34 điểm.

{{< console file="5.7-logs.png" alt="CloudWatch Logs ghi sự kiện run_completed của lượt thu thập lúc 07:05 UTC ngày 28/12/2026. Lambda thu thập đủ 34 điểm, không có điểm lỗi và ghi 68 tệp." >}}

#### Bài học: vì sao alarm Heartbeat báo trễ 4 giờ

Alarm khó nhất là alarm phát hiện **pipeline ngừng chạy**. Khi pipeline ngừng thì không có metric nào được gửi. "Không có số liệu" lại rất dễ bị hiểu nhầm là "mọi thứ ổn".

**Thiết kế ban đầu:** `DataAgeMinutes > 180`, kỳ 1 giờ, 2/2 kỳ, `TreatMissingData: breaching`. Theo lý thuyết, lỡ hai lượt chạy thì sau khoảng 2 giờ alarm phải bật.

**Thực tế (ca T11, ngày 15/12 trên stack QA):** lịch dừng lúc 10:49:26, nhưng alarm đến 14:50:34 mới bật, **trễ khoảng 4 giờ**.

**Nguyên nhân.** Khi kỳ gần nhất không có dữ liệu, CloudWatch không xem ngay đó là vi phạm. Nó lùi xa hơn số kỳ đánh giá để tìm các điểm dữ liệu cũ, và các điểm cũ đó đều "tốt". `TreatMissingData` chỉ áp dụng khi cả khoảng lùi đó đều trống, mà điều này mất gần gấp đôi thời gian dự tính.

**Cách sửa (16/12).** Không để CloudWatch tự quyết với kỳ trống nữa: dùng metric math để **điền giá trị vào từng kỳ trống**.

```yaml
Metrics:
  - Id: age
    MetricStat: { Metric: { Namespace: AQIPipeline, MetricName: DataAgeMinutes }, Period: 900, Stat: Maximum }
    ReturnData: false
  - Id: filled
    Expression: FILL(age, 181)     # kỳ 15 phút nào trống thì coi như dữ liệu đã 181 phút tuổi
    ReturnData: true
Threshold: 180
EvaluationPeriods: 9
DatapointsToAlarm: 9               # 9 × 15 phút = 2 giờ 15 phút
```

Kỳ ngắn 15 phút làm thời điểm báo động chính xác hơn. Cần 9/9 kỳ, nên lỡ **một** lượt chạy (khoảng 4 kỳ trống) chưa báo động, còn lỡ **hai** lượt thì có.

**Kiểm chứng.** Bạn cùng nhóm thử lại trên stack QA ngày 17/12: alarm bật sau **2 giờ 15 phút 17 giây** và về `OK` khoảng **26 giây** sau lượt chạy phục hồi. Rule mới được áp dụng lên production lúc 23:13 ngày 17/12 và giữ `OK` qua các lượt chạy sau đó.

![Heartbeat sau khi sửa](/images/5-Workshop/heartbeat.png)

{{% notice tip %}}
Bài học rút ra: với alarm kiểu "im lặng là có chuyện", đừng chỉ dựa vào `TreatMissingData`. Hãy **thử thật bằng cách tắt nguồn dữ liệu** rồi đo thời gian, vì `set-alarm-state` chỉ kiểm tra được email chứ không kiểm tra được logic của alarm.
{{% /notice %}}

##### Xem trên AWS Console

1. Alarm **Heartbeat**: biểu đồ và biểu thức metric math `FILL(age,181)`.

{{< console file="5.7-heartbeat.png" alt="Đồ thị aqi-pipeline-heartbeat trong 12 giờ, với ngưỡng 180 phút và dải trạng thái OK" >}}

{{< console file="5.7-heartbeat-details.png" alt="Cấu hình Heartbeat dùng FILL(age, 181), chu kỳ 15 phút và ngưỡng trên 180 phút trong 9 điểm liên tiếp" >}}

#### Tự thử

```bash
# Thử email (không kiểm tra logic alarm)
aws cloudwatch set-alarm-state --alarm-name aqi-pipeline-aqi-high-hanoi \
  --state-value ALARM --state-reason "Workshop test" --profile fcaj-workshop --region ap-southeast-2

# Thử thật Heartbeat: tắt lịch, chờ khoảng 2 giờ 15 phút, rồi bật lại
sam deploy --parameter-overrides AlertEmail=<email> ScheduleState=DISABLED
sam deploy --parameter-overrides AlertEmail=<email> ScheduleState=ENABLED
```
