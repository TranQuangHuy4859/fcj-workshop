---
title: "Amazon DynamoDB - Tạo bảng DriverMonitoringEvents"
date: 2026-11-29
weight: 1
chapter: false
pre: "<b> 5.4.1. </b>"
---
Trong hệ thống **FCAJ (Driver Drowsiness Monitoring System)**, Amazon DynamoDB được sử dụng làm tầng lưu trữ dữ liệu sự kiện trên AWS Cloud (Cloud Persistence Layer).

Sau khi hệ thống Local Edge AI phát hiện các hành vi bất thường như buồn ngủ, ngáp hoặc mất tập trung, những sự kiện này sẽ được gửi lên Cloud để lưu trữ và phục vụ việc theo dõi lịch sử hoạt động của tài xế.

**Amazon DynamoDB** là dịch vụ cơ sở dữ liệu NoSQL được quản lý hoàn toàn (Fully Managed), phù hợp với hệ thống cần tiếp nhận dữ liệu liên tục, có khả năng mở rộng linh hoạt và yêu cầu độ trễ đọc/ghi thấp. Đặc biệt, chế độ On-demand giúp hệ thống tự động điều chỉnh năng lực xử lý theo lưu lượng thực tế mà không cần quản lý máy chủ cơ sở dữ liệu.

Trong phạm vi triển khai FCAJ, bảng dữ liệu được đặt tên là `DriverMonitoringEvents`, dùng để lưu trữ thông tin chi tiết của từng sự kiện giám sát tài xế.

---

## 1. Thiết kế bảng và cấu trúc khóa chính (Primary Key Design)

Trước khi tạo bảng, cần xác định cách tổ chức dữ liệu sao cho có thể truy vấn lịch sử sự kiện của từng tài xế một cách nhanh chóng và hiệu quả.

Bảng `DriverMonitoringEvents` sử dụng **Composite Primary Key**, bao gồm hai thành phần:

| Thành phần | Tên thuộc tính | Kiểu dữ liệu | Mục đích sử dụng |
|---|---|---|---|
| Partition Key (PK) | `driver_id` | String (S) | Xác định tài xế, gom nhóm các sự kiện theo từng tài xế |
| Sort Key (SK) | `timestamp` | String (S) | Lưu thời điểm xảy ra sự kiện, hỗ trợ sắp xếp và truy vấn theo thời gian |

**Giải thích thiết kế:**

- **Partition Key – `driver_id`:** Mỗi tài xế có một mã định danh riêng, ví dụ `DRV-001`. Các sự kiện của cùng một tài xế được truy vấn thông qua khóa này.
- **Sort Key – `timestamp`:** Lưu thời điểm xảy ra sự kiện theo định dạng ISO 8601 UTC, ví dụ `2026-03-31T14:52:10.412Z`. Định dạng này cho phép sắp xếp dữ liệu theo thứ tự thời gian.
- **Composite Primary Key:** Kết hợp hai thuộc tính giúp một tài xế có thể lưu trữ nhiều sự kiện khác nhau tại các thời điểm khác nhau.

Với thiết kế này, hệ thống có thể sử dụng thao tác **Query** để lấy lịch sử sự kiện của một tài xế thay vì phải Scan toàn bộ bảng. Khi cần lấy sự kiện mới nhất trước, có thể sử dụng tùy chọn `ScanIndexForward = false`.

### Các bước tạo bảng trên AWS Management Console

**Bước 1: Truy cập Amazon DynamoDB**

- Đăng nhập vào AWS Management Console.
- Chuyển Region sang `Asia Pacific (Singapore) – ap-southeast-1`.
- Tìm kiếm và truy cập dịch vụ **Amazon DynamoDB**.
- Trong thanh điều hướng bên trái, chọn **Tables**.
- Nhấn **Create table** để bắt đầu tạo bảng mới.

**Bước 2: Cấu hình thông tin bảng**

Tại mục **Table details**, thiết lập các thông số:

| Trường cấu hình | Giá trị |
|---|---|
| Table name | `DriverMonitoringEvents` |
| Partition key | `driver_id` |
| Partition key type | String |
| Sort key | `timestamp` |
| Sort key type | String |

**Bước 3: Cấu hình Table Settings**

Tại mục **Table settings**, chọn **Customize settings** và thiết lập:

- **Capacity mode:** Chọn `On-demand` để DynamoDB tự động điều chỉnh khả năng đọc/ghi theo lưu lượng truy cập thực tế.
- **Encryption at rest:** Sử dụng mặc định `AWS owned key` để mã hóa dữ liệu được lưu trữ trong bảng.

Chế độ On-demand phù hợp với FCAJ vì tần suất phát sinh sự kiện không cố định. Khi không có sự kiện mới, hệ thống không cần duy trì mức Provisioned Read/Write Capacity cố định.

**Bước 4: Hoàn tất tạo bảng**

- Kiểm tra lại toàn bộ thông tin cấu hình.
- Nhấn **Create table**.
- Chờ AWS hoàn tất quá trình khởi tạo.
- Kiểm tra trạng thái bảng chuyển sang `Active`.

Sau khi trạng thái chuyển sang Active, bảng `DriverMonitoringEvents` đã sẵn sàng để tiếp nhận và lưu trữ dữ liệu sự kiện từ các thành phần Cloud của hệ thống.

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/06-dynamodb-table-overview.png" alt="Tổng quan cấu hình bảng DriverMonitoringEvents trên Amazon DynamoDB" style="width: 92%; max-width: 1020px; border-radius: 8px;">
  <p><em>Hình 1. Tổng quan bảng DriverMonitoringEvents trên Amazon DynamoDB với Partition Key là driver_id, Sort Key là timestamp và trạng thái Active tại Region ap-southeast-1.</em></p>
</div>

---

## 2. Cấu trúc dữ liệu sự kiện (Event Data Structure)

Sau khi tạo bảng thành công, bước tiếp theo là kiểm tra cấu trúc dữ liệu được lưu trữ trong DynamoDB.

Trong FCAJ, Local Edge AI chịu trách nhiệm xử lý hình ảnh từ camera, phân tích các đặc trưng khuôn mặt và xác định trạng thái của tài xế. Khi phát hiện hành vi bất thường vượt ngưỡng cấu hình, hệ thống tạo một sự kiện giám sát và đồng bộ dữ liệu lên Cloud.

Mỗi bản ghi được lưu dưới dạng một Item trong DynamoDB với các thuộc tính chính như sau:

```json
{
  "driver_id": "DRV-001",
  "timestamp": "2026-03-31T14:52:10.412Z",
  "event_id": "evt_1743432730412_a8f92c",
  "event_type": "DROWSINESS_EYE_CLOSURE",
  "severity": "CRITICAL",
  "duration_sec": 1.85,
  "confidence": 0.94,
  "ear_value": 0.142,
  "mar_value": 0.215,
  "head_yaw": -3.4,
  "head_pitch": 4.1,
  "edge_intervention": "VIETNAMESE_VOICE_ALERT_TRIGGERED",
  "source": "FCAJ_EDGE_FASTAPI_V2"
}
```

### Ý nghĩa các thuộc tính trong bản ghi

| Thuộc tính | Mô tả |
|---|---|
| `driver_id` | Mã định danh tài xế phát sinh sự kiện |
| `timestamp` | Thời điểm xảy ra sự kiện theo chuẩn UTC |
| `event_id` | Mã định danh duy nhất của sự kiện |
| `event_type` | Loại hành vi bất thường được phát hiện |
| `severity` | Mức độ nghiêm trọng của sự kiện |
| `duration_sec` | Thời gian hành vi bất thường kéo dài |
| `confidence` | Độ tin cậy của kết quả nhận diện |
| `ear_value` | Giá trị Eye Aspect Ratio, dùng để đánh giá trạng thái nhắm mắt |
| `mar_value` | Giá trị Mouth Aspect Ratio, dùng để đánh giá hành vi ngáp |
| `head_yaw` | Góc quay đầu theo trục Yaw |
| `head_pitch` | Góc cúi hoặc ngẩng đầu theo trục Pitch |
| `edge_intervention` | Hành động cảnh báo được thực hiện tại Edge |
| `source` | Thành phần hệ thống gửi dữ liệu sự kiện lên Cloud |

Việc lưu trữ các thông số như `ear_value`, `mar_value`, `head_yaw` và `head_pitch` giúp hệ thống không chỉ ghi nhận loại sự kiện mà còn lưu lại các thông tin phục vụ việc phân tích nguyên nhân và đánh giá hành vi của tài xế.

Đặc biệt, thuộc tính `edge_intervention` cho biết hệ thống đã thực hiện hành động cảnh báo nào tại thiết bị Edge. Điều này giúp phân biệt rõ trách nhiệm giữa hai tầng xử lý:

- **Edge Layer:** Phát hiện hành vi bất thường và phát cảnh báo âm thanh trực tiếp trên laptop, không phụ thuộc vào kết nối Internet.
- **Cloud Layer:** Tiếp nhận và lưu trữ lịch sử sự kiện, phục vụ việc theo dõi, thống kê và phân tích dữ liệu.

---

## 3. Kiểm tra dữ liệu trên DynamoDB (Explore Table Items)

Sau khi bảng được khởi tạo, cần xác nhận dữ liệu sự kiện đã được ghi nhận chính xác trong Amazon DynamoDB.

Thao tác này giúp kiểm tra quá trình đồng bộ dữ liệu từ Local Edge lên AWS Cloud và đảm bảo các thuộc tính trong bản ghi được lưu trữ đúng với thiết kế ban đầu.

### Các bước kiểm tra dữ liệu

**Bước 1: Truy cập Explore Table Items**

- Mở bảng `DriverMonitoringEvents` trong Amazon DynamoDB.
- Tại thanh điều hướng bên trái, chọn **Explore table items**.

**Bước 2: Thực hiện truy vấn dữ liệu**

Tại giao diện Explore table items:

- Chọn bảng `DriverMonitoringEvents`.
- Sử dụng thao tác **Query** để truy vấn theo Partition Key `driver_id`.
- Nhập mã tài xế cần kiểm tra, ví dụ `DRV-001`.
- Nhấn **Run** để thực hiện truy vấn.

Có thể sử dụng **Scan** để kiểm tra các bản ghi trong bảng ở phạm vi rộng hơn. Tuy nhiên, đối với việc truy xuất lịch sử của một tài xế cụ thể, nên ưu tiên Query để tận dụng thiết kế khóa chính.

**Bước 3: Xác nhận các bản ghi sự kiện**

Sau khi truy vấn thành công, kiểm tra khu vực **Items returned** để xác nhận các thông tin:

- `driver_id` và `timestamp` được lưu trữ chính xác.
- `event_type` thể hiện đúng loại hành vi bất thường.
- `severity` phản ánh mức độ cảnh báo.
- Các thông số nhận diện như `ear_value`, `mar_value`, `head_yaw` và `head_pitch` được ghi nhận đầy đủ.
- `edge_intervention` thể hiện hành động cảnh báo đã được thực hiện tại thiết bị Edge.

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/07-dynamodb-event-records.png" alt="Danh sách các bản ghi sự kiện giám sát tài xế trong DynamoDB" style="width: 92%; max-width: 1020px; border-radius: 8px;">
  <p><em>Hình 2. Các bản ghi sự kiện giám sát tài xế được hiển thị trong Explore table items của Amazon DynamoDB.</em></p>
</div>

---

## 4. Kết quả triển khai và vai trò trong kiến trúc FCAJ

Sau khi hoàn thành các bước cấu hình và kiểm tra, bảng `DriverMonitoringEvents` đã được tạo trên Amazon DynamoDB với cấu trúc khóa chính phù hợp cho việc lưu trữ dữ liệu sự kiện theo từng tài xế.

Các kết quả chính:

- Tạo thành công bảng `DriverMonitoringEvents` tại Region `ap-southeast-1`.
- Cấu hình Composite Primary Key gồm `driver_id` và `timestamp`.
- Sử dụng chế độ On-demand để tự động điều chỉnh năng lực đọc/ghi.
- Thiết lập mã hóa dữ liệu khi lưu trữ (Encryption at Rest).
- Kiểm tra cấu trúc bản ghi JSON và các thuộc tính giám sát tài xế.
- Xác nhận dữ liệu sự kiện hiển thị trong giao diện Explore table items.

**Vai trò của DynamoDB trong hệ thống:**

DynamoDB là thành phần lưu trữ dữ liệu sự kiện của FCAJ trên Cloud. Dữ liệu sau khi được tiếp nhận có thể tiếp tục được sử dụng bởi các thành phần xử lý phía sau để xây dựng API, hiển thị lịch sử cảnh báo và hỗ trợ theo dõi tình trạng tài xế.

Đây là nền tảng dữ liệu quan trọng cho các bước triển khai tiếp theo, đặc biệt là tích hợp AWS Lambda để xử lý sự kiện và Amazon API Gateway để cung cấp dữ liệu cho giao diện giám sát.

**Kết luận:** Việc triển khai Amazon DynamoDB hoàn thành bước thiết lập tầng lưu trữ dữ liệu trên AWS Cloud, tạo cơ sở cho quá trình tích hợp và vận hành các dịch vụ Serverless tiếp theo trong kiến trúc FCAJ.
