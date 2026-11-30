---
title: "Amazon API Gateway & CloudWatch - Cấu hình HTTP API, CORS và Alarms"
date: 2026-11-29
weight: 3
chapter: false
pre: "<b> 5.4.3. </b>"
---
Trong bước này, hệ thống triển khai đồng thời **Dịch vụ AWS 3 (Amazon API Gateway)** để tạo cổng giao tiếp HTTPS cho thiết bị Edge và giao diện Web, cùng với **Dịch vụ AWS 4 (Amazon CloudWatch Logs & CloudWatch Alarms)** để theo dõi hoạt động, độ trễ và phát hiện các lỗi vận hành trong kiến trúc Serverless của FCAJ.

Amazon API Gateway đóng vai trò là điểm tiếp nhận các HTTP request từ bên ngoài và định tuyến chúng đến các hàm AWS Lambda tương ứng. Trong khi đó, Amazon CloudWatch cung cấp khả năng ghi nhật ký thực thi và thiết lập cảnh báo khi các chỉ số hệ thống vượt ngưỡng cho phép.

---

## 1. Dịch vụ AWS 3: Amazon API Gateway – Khởi tạo HTTP API (`fcaj-driver-monitoring-api`)

Trong FCAJ, **Amazon API Gateway HTTP API** được sử dụng để cung cấp các endpoint HTTPS cho thiết bị Edge và giao diện React Dashboard. HTTP API phù hợp với kiến trúc Serverless nhờ mô hình triển khai đơn giản và chi phí thường thấp hơn REST API đối với các nhu cầu tích hợp HTTP phổ biến.

### Cấu hình Routes và Lambda Integrations

**Bước 1: Tạo HTTP API**

- Đăng nhập vào **AWS Management Console**.
- Chuyển Region sang `Asia Pacific (Singapore) – ap-southeast-1`.
- Tìm kiếm và mở **Amazon API Gateway**.
- Chọn **Create API**.
- Tại mục **HTTP API**, nhấn **Build**.

**Bước 2: Đặt tên API**

Cấu hình tên API:

| Configuration | Value |
|---|---|
| API type | HTTP API |
| API name | `fcaj-driver-monitoring-api` |
| Region | `ap-southeast-1` |
| API ID | `o0ffwvi2v5` |

**Bước 3: Cấu hình Routes và Lambda Integrations**

Tạo hai Route sử dụng chung đường dẫn `/events`, nhưng khác HTTP method và Lambda Integration:

| Route | Lambda Integration | Chức năng |
|---|---|---|
| `POST /events` | `DriverEventWriter` | Tiếp nhận dữ liệu sự kiện từ thiết bị Edge hoặc trình duyệt và chuyển đến Lambda để lưu vào DynamoDB |
| `GET /events` | `DriverEventReader` | Truy vấn lịch sử sự kiện và cung cấp dữ liệu cho các trang Cloud Sync, Event Logs và Analytics |

Đối với mỗi Route:

- Chọn **Create** hoặc **Add route**.
- Nhập HTTP method và đường dẫn tương ứng.
- Chọn Lambda Integration.
- Chỉ định đúng hàm Lambda.
- Lưu cấu hình Route.

**Bước 4: Cấu hình Stage**

Giữ Stage mặc định là `$default` và bật **Auto-deploy** để các thay đổi cấu hình được tự động triển khai.

Sau khi hoàn tất, Invoke URL của API là:

`https://o0ffwvi2v5.execute-api.ap-southeast-1.amazonaws.com`

Các endpoint hoàn chỉnh:

- `POST https://o0ffwvi2v5.execute-api.ap-southeast-1.amazonaws.com/events`
- `GET https://o0ffwvi2v5.execute-api.ap-southeast-1.amazonaws.com/events`

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/10-api-gateway-routes.png" alt="Cấu hình Routes POST events và GET events trên Amazon API Gateway" style="width: 92%; max-width: 1020px; border-radius: 8px;">
  <p><em>Hình 5. Cấu hình hai Route POST /events và GET /events trên HTTP API fcaj-driver-monitoring-api, lần lượt tích hợp với DriverEventWriter và DriverEventReader.</em></p>
</div>

---

## 2. Cấu hình Cross-Origin Resource Sharing (CORS) trên API Gateway

Trong FCAJ, giao diện React Dashboard được triển khai trên Amazon CloudFront với domain:

`https://di8pw2yp8likv.cloudfront.net`

Ngoài ra, trong quá trình phát triển và kiểm thử, giao diện Local cũng cần gọi API trực tiếp từ:

`http://localhost:5173`

Do giao diện và API Gateway sử dụng các domain khác nhau, trình duyệt áp dụng cơ chế **Cross-Origin Resource Sharing (CORS)** để kiểm soát các request giữa những nguồn khác nhau.

Đối với các request có phương thức hoặc header cần kiểm tra trước, trình duyệt có thể gửi **Preflight OPTIONS request** để xác nhận API có cho phép nguồn, HTTP method và header tương ứng hay không.

### Các bước cấu hình CORS

**Bước 1: Truy cập CORS**

- Mở API `fcaj-driver-monitoring-api` trong Amazon API Gateway.
- Trong menu **Develop**, chọn **CORS**.

**Bước 2: Cấu hình CORS**

Thiết lập các thông số sau:

| Configuration | Value |
|---|---|
| Access-Control-Allow-Origin | `*` hoặc khai báo các origin cụ thể |
| Allowed Origins (nếu giới hạn) | `https://di8pw2yp8likv.cloudfront.net`, `http://localhost:5173` |
| Access-Control-Allow-Headers | `content-type`, `authorization`, `x-driver-id` |
| Access-Control-Allow-Methods | `GET`, `POST`, `OPTIONS` |
| Access-Control-Max-Age | `300` seconds |

**Bước 3: Lưu cấu hình**

- Kiểm tra lại các giá trị đã thiết lập.
- Nhấn **Save** để lưu cấu hình CORS.
- Nếu Stage không bật Auto-deploy, cần triển khai lại API để áp dụng thay đổi.

Cấu hình này cho phép giao diện CloudFront và môi trường Local gửi request đến API Gateway theo các origin, method và header đã được cho phép.

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/11-api-gateway-cors.png" alt="Cấu hình CORS trên Amazon API Gateway" style="width: 92%; max-width: 1020px; border-radius: 8px;">
  <p><em>Hình 6. Cấu hình CORS trên Amazon API Gateway để cho phép giao diện CloudFront và môi trường Local gửi request đến các endpoint của FCAJ.</em></p>
</div>

---

## 3. Dịch vụ AWS 4: Amazon CloudWatch – Giám sát Logs, Metrics và CloudWatch Alarms

Sau khi triển khai API Gateway và kết nối với hai hàm Lambda, hệ thống cần có cơ chế giám sát để phát hiện sớm các sự cố trong quá trình xử lý dữ liệu.

**Amazon CloudWatch** được sử dụng để theo dõi hoạt động của các hàm Lambda, lưu trữ nhật ký thực thi và thiết lập cảnh báo dựa trên các chỉ số quan trọng của AWS Lambda và API Gateway.

Trong FCAJ, việc giám sát tập trung vào ba khía cạnh:

- **Execution Logs:** Theo dõi quá trình thực thi và thông tin lỗi của Lambda.
- **Metrics:** Theo dõi số lượng lỗi, độ trễ và tình trạng xử lý request.
- **CloudWatch Alarms:** Tự động phát cảnh báo khi các chỉ số vượt ngưỡng cấu hình.

### A. Giám sát nhật ký thực thi bằng CloudWatch Log Groups

Mỗi hàm AWS Lambda có một Log Group tương ứng trên Amazon CloudWatch Logs. Khi `DriverEventWriter` hoặc `DriverEventReader` được kích hoạt, Lambda tự động ghi các thông tin vận hành như:

- `START RequestId`: Bắt đầu một lần thực thi Lambda.
- Các thông tin được ghi bằng lệnh `print()` trong mã nguồn.
- `END RequestId`: Kết thúc lần thực thi.
- `REPORT`: Thông tin tổng kết như `Duration`, `Billed Duration`, `Max Memory Used`.

Hai Log Group được sử dụng trong FCAJ:

| Lambda Function | CloudWatch Log Group |
|---|---|
| `DriverEventWriter` | `/aws/lambda/DriverEventWriter` |
| `DriverEventReader` | `/aws/lambda/DriverEventReader` |

**Các bước kiểm tra Log Groups:**

1. Mở **Amazon CloudWatch** trên AWS Console.
2. Chọn **Logs** → **Log groups**.
3. Tìm kiếm `/aws/lambda/DriverEventWriter`.
4. Mở Log Group và chọn Log Stream mới nhất.
5. Kiểm tra các thông tin thực thi và lỗi phát sinh.
6. Thực hiện tương tự với `/aws/lambda/DriverEventReader`.

Thông qua các nhật ký này, có thể xác định thời gian thực thi, mức sử dụng bộ nhớ và nguyên nhân lỗi khi Lambda không xử lý được request.

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/14-cloudwatch-logs.png" alt="CloudWatch Log Groups giám sát hai hàm AWS Lambda" style="width: 92%; max-width: 1020px; border-radius: 8px;">
  <p><em>Hình 7. Giám sát các Log Group /aws/lambda/DriverEventWriter và /aws/lambda/DriverEventReader trên Amazon CloudWatch.</em></p>
</div>

### B. Thiết lập CloudWatch Alarms – Cảnh báo vận hành tự động

Bên cạnh việc ghi nhật ký, FCAJ sử dụng **CloudWatch Alarms** để theo dõi các chỉ số quan trọng và phát hiện sớm những vấn đề trong luồng xử lý Cloud.

Ba CloudWatch Alarms được cấu hình như sau:

| CloudWatch Alarm | Namespace / Metric | Điều kiện kích hoạt | Ý nghĩa vận hành |
|---|---|---|---|
| `FCAJ-Lambda-Writer-Errors-Alarm` | `AWS/Lambda` → `Errors` (`DriverEventWriter`) | `Errors >= 1` trong 1 phút, 1/1 datapoint | Phát hiện khi Lambda Writer gặp lỗi trong quá trình lưu sự kiện vào DynamoDB |
| `FCAJ-APIGW-5XX-ServerError-Alarm` | `AWS/ApiGateway` → `5xx` (`ApiId: o0ffwvi2v5`) | `5xx > 0` trong 5 phút | Phát hiện lỗi phía máy chủ hoặc lỗi tích hợp trong quá trình xử lý request |
| `FCAJ-APIGW-Latency-High-Alarm` | `AWS/ApiGateway` → `Latency` (p95) | p95 Latency > 1500 ms trong 5 phút | Phát hiện độ trễ API tăng cao, ảnh hưởng đến thời gian đồng bộ dữ liệu Cloud |

**Giải thích các chỉ số giám sát:**

- **Lambda Errors:** Đếm số lần thực thi Lambda kết thúc với lỗi. Chỉ số này giúp phát hiện sự cố trong quá trình xử lý và ghi dữ liệu.
- **API Gateway 5xx:** Theo dõi các phản hồi lỗi phía máy chủ, có thể liên quan đến lỗi tích hợp Lambda hoặc sự cố xử lý request.
- **API Gateway Latency (p95):** Theo dõi phân vị thứ 95 của độ trễ API. Khi p95 vượt 1500 ms, phần lớn request có thời gian phản hồi cao hơn mức mong muốn.

#### Các bước tạo CloudWatch Alarm trên AWS Console

**Bước 1: Truy cập CloudWatch Alarms**

- Mở **Amazon CloudWatch**.
- Chọn **Alarms** → **All alarms**.
- Nhấn **Create alarm**.

**Bước 2: Chọn Metric**

- Nhấn **Select metric**.
- Chọn đúng Namespace tương ứng:
  - `AWS/Lambda` cho chỉ số Lambda Errors.
  - `AWS/ApiGateway` cho các chỉ số API Gateway.
- Chọn Metric và Dimension tương ứng với hàm Lambda hoặc API ID.
- Nhấn **Select metric** để tiếp tục.

**Bước 3: Cấu hình điều kiện**

Thiết lập Statistic, Period, Threshold và Evaluation periods theo bảng cấu hình ba Alarm ở trên.

Đối với Alarm độ trễ p95, chọn thống kê phân vị **p95** thay vì chỉ sử dụng Average để theo dõi các request có độ trễ cao.

**Bước 4: Đặt tên và tạo Alarm**

Đặt tên theo đúng quy ước:

- `FCAJ-Lambda-Writer-Errors-Alarm`
- `FCAJ-APIGW-5XX-ServerError-Alarm`
- `FCAJ-APIGW-Latency-High-Alarm`

Sau khi kiểm tra cấu hình, nhấn **Create alarm** để hoàn tất. Có thể cấu hình thêm Amazon SNS làm Alarm action nếu cần gửi thông báo đến email hoặc các hệ thống nhận cảnh báo khác.

#### Ví dụ tạo Lambda Error Alarm bằng AWS CLI

Có thể sử dụng AWS CLI để tạo Alarm theo dõi lỗi của hàm `DriverEventWriter`:

```bash
aws cloudwatch put-metric-alarm \
  --alarm-name "FCAJ-Lambda-Writer-Errors-Alarm" \
  --alarm-description "Alert when DriverEventWriter fails to persist events to DynamoDB" \
  --namespace "AWS/Lambda" \
  --metric-name "Errors" \
  --dimensions Name=FunctionName,Value=DriverEventWriter \
  --statistic Sum \
  --period 60 \
  --evaluation-periods 1 \
  --threshold 1 \
  --comparison-operator GreaterThanOrEqualToThreshold \
  --treat-missing-data notBreaching \
  --region ap-southeast-1
```

Lệnh trên tạo Alarm với chu kỳ đánh giá 60 giây. Khi tổng số lỗi của `DriverEventWriter` đạt từ 1 lỗi trở lên trong một chu kỳ đánh giá, Alarm chuyển sang trạng thái `ALARM`.

---

## 4. Kết quả triển khai và vai trò trong kiến trúc FCAJ

Sau khi hoàn thành cấu hình Amazon API Gateway và Amazon CloudWatch, hệ thống đã có cổng giao tiếp HTTPS và cơ chế giám sát các thành phần Serverless.

**Kết quả triển khai:**

- Tạo thành công HTTP API `fcaj-driver-monitoring-api` tại Region `ap-southeast-1`.
- Cấu hình Route `POST /events` tích hợp với Lambda `DriverEventWriter`.
- Cấu hình Route `GET /events` tích hợp với Lambda `DriverEventReader`.
- Sử dụng Stage `$default` với Auto-deploy.
- Cấu hình CORS cho phép giao diện CloudFront và môi trường Local truy cập API theo các origin, method và header được khai báo.
- Kiểm tra CloudWatch Log Groups của hai hàm Lambda.
- Xây dựng ba CloudWatch Alarms theo dõi Lambda Errors, API Gateway 5xx và API Gateway Latency.

**Vai trò của các dịch vụ trong luồng xử lý FCAJ:**

| Thành phần | Vai trò |
|---|---|
| Amazon API Gateway | Tiếp nhận HTTP request từ Edge và React Dashboard |
| `POST /events` | Chuyển dữ liệu sự kiện đến `DriverEventWriter` |
| `GET /events` | Chuyển yêu cầu truy vấn đến `DriverEventReader` |
| Amazon CloudWatch Logs | Lưu nhật ký thực thi và thông tin lỗi của Lambda |
| Amazon CloudWatch Alarms | Phát hiện các chỉ số vượt ngưỡng giám sát |

**Luồng xử lý tổng thể:**

1. Thiết bị Edge phát hiện hành vi bất thường và tạo sự kiện giám sát.
2. Dữ liệu được gửi qua HTTPS đến API Gateway bằng `POST /events`.
3. API Gateway chuyển request đến `DriverEventWriter`.
4. Lambda Writer lưu sự kiện vào DynamoDB.
5. React Dashboard gọi `GET /events` để truy vấn lịch sử sự kiện.
6. API Gateway chuyển request đến `DriverEventReader`.
7. Lambda Reader đọc dữ liệu từ DynamoDB và trả JSON về giao diện.
8. CloudWatch ghi nhận nhật ký thực thi và theo dõi các chỉ số vận hành của hệ thống.

**Kết luận:** Việc triển khai Amazon API Gateway và Amazon CloudWatch hoàn thiện lớp giao tiếp và giám sát của kiến trúc Serverless FCAJ. API Gateway giúp kết nối thiết bị Edge, các hàm Lambda và React Dashboard thông qua các endpoint HTTPS. CloudWatch cung cấp nhật ký và cảnh báo để hỗ trợ theo dõi, phát hiện và xử lý sự cố trong quá trình vận hành hệ thống.
