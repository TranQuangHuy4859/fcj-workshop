---
title: "Luồng 2 - Triển khai 6 Dịch vụ AWS Cloud"
date: 2026-11-29
weight: 4
chapter: false
pre: "<b> 5.4. </b>"
---
## 1. Tổng quan kiến trúc AWS Cloud

Sau khi **Luồng 1 (Local Edge AI)** hoàn tất việc phân tích hình ảnh từ webcam, hệ thống có thể phát hiện các hành vi như buồn ngủ, ngáp, quay đầu hoặc mất tập trung và phát cảnh báo bằng giọng nói tiếng Việt ngay trên máy tính. Những sự kiện này được đóng gói thành dữ liệu JSON nhỏ gọn để đồng bộ lên AWS Cloud.

Điểm quan trọng trong thiết kế của dự án là **không truyền tải hình ảnh hoặc video webcam lên Cloud**. Toàn bộ quá trình xử lý hình ảnh và nhận diện khuôn mặt được thực hiện trực tiếp tại Edge. AWS chỉ tiếp nhận các thông tin sự kiện cần thiết, chẳng hạn như mã tài xế, loại cảnh báo, thời điểm xảy ra, trạng thái đồng bộ và các chỉ số nhận diện liên quan.

Luồng 2 được triển khai trên AWS tại khu vực **Asia Pacific (Singapore) – `ap-southeast-1`**. Kiến trúc sử dụng mô hình **Event-Driven Serverless**, kết hợp sáu dịch vụ AWS cốt lõi để tiếp nhận, xử lý, lưu trữ, giám sát và phân phối ứng dụng.

Mục tiêu của kiến trúc:

- **Scalability:** Tự động đáp ứng khi số lượng sự kiện hoặc lượt truy cập tăng lên.
- **Availability:** Tận dụng các dịch vụ AWS được quản lý để giảm công việc vận hành hạ tầng.
- **Security:** Sử dụng IAM để kiểm soát quyền truy cập, HTTPS/TLS để bảo vệ dữ liệu khi truyền tải.
- **Cost Optimization:** Ưu tiên mô hình thanh toán theo mức sử dụng thực tế.
- **Privacy by Design:** Chỉ đồng bộ dữ liệu sự kiện, không tải video hoặc khung hình webcam lên AWS.

## 2. Sáu dịch vụ AWS được sử dụng trong dự án

| STT | Dịch vụ AWS | Tài nguyên triển khai thực tế | Vai trò trong hệ thống |
|---|---|---|---|
| **1** | **Amazon DynamoDB** | Table `DriverMonitoringEvents` | Lưu trữ lịch sử sự kiện giám sát tài xế, sử dụng `driver_id` làm Partition Key và `timestamp` làm Sort Key. |
| **2** | **AWS Lambda + IAM** | `DriverEventWriter`, `DriverEventReader` (Python 3.12) | Xử lý nghiệp vụ Serverless: tiếp nhận, kiểm tra dữ liệu, ghi sự kiện và truy vấn lịch sử từ DynamoDB. IAM Execution Role cấp quyền cần thiết cho Lambda. |
| **3** | **Amazon API Gateway** | HTTP API `fcaj-driver-monitoring-api` (`o0ffwvi2v5`) | Cung cấp các API HTTPS như `POST /events` và `GET /events`, làm cầu nối giữa ứng dụng Edge/Web và Lambda. |
| **4** | **Amazon CloudWatch** | Lambda Log Groups và CloudWatch Alarms | Thu thập log, theo dõi số lần gọi, độ trễ, lỗi Lambda và các chỉ số vận hành của API. |
| **5** | **Amazon S3** | Bucket `fcaj-driver-monitoring-phuong2026` | Lưu trữ các tệp build tĩnh của ứng dụng React (`dist/`) và tài nguyên frontend cần thiết để triển khai. |
| **6** | **Amazon CloudFront** | Distribution `E1KN2MX5SSCDN2` – `di8pw2yp8likv.cloudfront.net` | Phân phối ứng dụng frontend thông qua CDN, cung cấp HTTPS để trình duyệt có thể sử dụng các tính năng như Webcam và Web Audio. |

Ngoài sáu dịch vụ trên, **AWS IAM** được sử dụng xuyên suốt để quản lý danh tính và quyền truy cập. IAM không phải là một dịch vụ xử lý dữ liệu riêng trong luồng, nhưng đóng vai trò quan trọng trong việc bảo vệ tài nguyên AWS.

## 3. Luồng hoạt động tổng thể giữa Edge và AWS Cloud

Dữ liệu được truyền từ máy tính của tài xế lên AWS theo trình tự sau:

1. **Local Edge AI:** Webcam thu nhận hình ảnh và các mô hình AI xử lý trực tiếp trên máy tính. Khi phát hiện hành vi bất thường, hệ thống phát cảnh báo âm thanh ngay tại Edge.
2. **Event Generation:** Hệ thống tạo một bản ghi JSON chứa thông tin sự kiện, không bao gồm hình ảnh hoặc video gốc.
3. **API Gateway:** Ứng dụng gửi dữ liệu sự kiện đến endpoint `POST /events` thông qua kết nối HTTPS.
4. **AWS Lambda:** API Gateway chuyển yêu cầu đến hàm `DriverEventWriter`. Lambda kiểm tra dữ liệu đầu vào và thực hiện thao tác ghi vào DynamoDB.
5. **Amazon DynamoDB:** Sự kiện được lưu trữ để phục vụ việc truy vấn lịch sử giám sát. Khi người dùng cần xem dữ liệu, ứng dụng gọi `GET /events`, được xử lý bởi `DriverEventReader`.
6. **CloudWatch:** Log và các chỉ số vận hành được ghi nhận để hỗ trợ kiểm tra lỗi, theo dõi hiệu năng và phát hiện sự cố.
7. **S3 và CloudFront:** Ứng dụng React sau khi build được tải lên S3. CloudFront phân phối giao diện đến người dùng thông qua HTTPS.

## 4. Trình tự triển khai các thành phần AWS

Để hạn chế lỗi phụ thuộc giữa các tài nguyên, dự án triển khai theo thứ tự **Bottom-Up**, bắt đầu từ tầng lưu trữ dữ liệu, tiếp đến xử lý nghiệp vụ, giao tiếp API, giám sát và cuối cùng là phân phối giao diện frontend.

### 4.1. Amazon DynamoDB – Tạo bảng lưu trữ sự kiện

**[5.4.1. Amazon DynamoDB – Tạo bảng `DriverMonitoringEvents](5.4.1-create-iam-role/)**

Đầu tiên, tạo bảng `DriverMonitoringEvents` trong Amazon DynamoDB tại khu vực `ap-southeast-1`.

Bảng sử dụng thiết kế khóa chính phức hợp:

- **Partition Key:** `driver_id` – phân biệt dữ liệu của từng tài xế.
- **Sort Key:** `timestamp` – xác định thời điểm xảy ra sự kiện và hỗ trợ sắp xếp lịch sử theo thời gian.
- **Capacity Mode:** On-Demand – tự động đáp ứng nhu cầu đọc/ghi mà không cần cấu hình trước dung lượng cố định.

Sau khi tạo bảng, tiến hành thêm một số bản ghi thử nghiệm và kiểm tra khả năng truy vấn dữ liệu. Đây là tầng lưu trữ trung tâm để các hàm Lambda sử dụng trong những bước tiếp theo.

### 4.2. AWS Lambda và IAM – Xây dựng tầng xử lý nghiệp vụ

**[5.4.2. AWS Lambda & IAM – Tạo hàm `DriverEventWriter` và `DriverEventReader](5.4.2-create-s3-gateway-endpoint/)**

Sau khi có bảng DynamoDB, triển khai hai hàm AWS Lambda bằng **Python 3.12** và thư viện `boto3`:

- **`DriverEventWriter`:** Tiếp nhận dữ liệu từ API Gateway, kiểm tra các trường bắt buộc và ghi sự kiện vào DynamoDB.
- **`DriverEventReader`:** Truy vấn lịch sử sự kiện theo tài xế, hỗ trợ lọc và phân trang dữ liệu khi cần thiết.

Tiếp theo, cấu hình **IAM Execution Role** cho các hàm Lambda. Role chỉ được cấp những quyền cần thiết để truy cập bảng DynamoDB và ghi log lên CloudWatch theo nguyên tắc **Least Privilege**.

Sau khi triển khai, kiểm tra từng hàm bằng dữ liệu JSON mẫu để xác nhận khả năng ghi và đọc dữ liệu thành công.

### 4.3. Amazon API Gateway và CloudWatch – Kết nối API và giám sát hệ thống

**[5.4.3. Amazon API Gateway & CloudWatch – Cấu hình HTTP API, CORS và Alarms](5.4.3-test-endpoint/)**

Tiếp theo, sử dụng Amazon API Gateway để tạo HTTP API có tên `fcaj-driver-monitoring-api`, đóng vai trò là điểm giao tiếp giữa ứng dụng frontend và tầng xử lý Lambda.

Các endpoint chính:

| Method | Endpoint | Chức năng |
|---|---|---|
| `POST` | `/events` | Gửi sự kiện giám sát từ Edge lên AWS. |
| `GET` | `/events` | Truy vấn lịch sử sự kiện đã lưu trữ. |

Cấu hình tích hợp API Gateway với hai hàm Lambda tương ứng. Đồng thời, thiết lập **CORS** để cho phép các nguồn frontend hợp lệ, bao gồm CloudFront và môi trường Localhost trong quá trình phát triển, gửi yêu cầu đến API.

Sau khi API hoạt động, sử dụng CloudWatch để:

- Kiểm tra log thực thi của `DriverEventWriter` và `DriverEventReader`.
- Theo dõi số lượng request và độ trễ của API.
- Giám sát các lỗi Lambda thông qua chỉ số `Errors`.
- Theo dõi các lỗi HTTP như `4XX` và `5XX`.
- Thiết lập CloudWatch Alarms để hỗ trợ phát hiện sự cố vận hành.

Cuối bước này, kiểm thử hai endpoint bằng công cụ như Postman hoặc Swagger để xác nhận dữ liệu có thể được gửi lên và truy vấn từ DynamoDB.

### 4.4. Amazon S3 và CloudFront – Triển khai Frontend qua HTTPS

**[5.4.4. Amazon S3 & CloudFront – Lưu trữ Web và phân phối qua HTTPS](5.4.4-configure-route53/)**

Cuối cùng, triển khai giao diện frontend của hệ thống lên AWS.

Ứng dụng được phát triển bằng **React 19 + Vite**. Trước khi triển khai, chạy lệnh `npm run build` để tạo thư mục `dist/` chứa các tài nguyên tĩnh của ứng dụng.

Các bước thực hiện:

1. **Amazon S3:** Sử dụng bucket `fcaj-driver-monitoring-phuong2026` để lưu trữ các tệp frontend sau khi build.
2. **Amazon CloudFront:** Tạo hoặc cấu hình Distribution `E1KN2MX5SSCDN2` để phân phối nội dung từ S3.
3. **HTTPS/TLS:** Sử dụng domain CloudFront `di8pw2yp8likv.cloudfront.net` để cung cấp kết nối HTTPS cho trình duyệt.
4. **Frontend Integration:** Kiểm tra khả năng tải giao diện, gọi API Gateway và sử dụng các tính năng Webcam/Web Audio trên trình duyệt.

Sau khi triển khai, truy cập CloudFront URL để xác nhận giao diện được tải thành công và có thể giao tiếp với backend AWS.

## 5. Kết quả mong đợi

Sau khi hoàn thành bốn giai đoạn triển khai, Luồng 2 sẽ hình thành một hệ thống Cloud hoàn chỉnh với các thành phần:

- **DynamoDB:** Lưu trữ lịch sử sự kiện giám sát.
- **Lambda:** Xử lý nghiệp vụ đọc và ghi dữ liệu.
- **API Gateway:** Cung cấp giao diện API HTTPS cho ứng dụng.
- **CloudWatch:** Theo dõi log, lỗi và tình trạng vận hành.
- **S3:** Lưu trữ phiên bản frontend đã build.
- **CloudFront:** Phân phối giao diện ứng dụng qua HTTPS.

Sự kết hợp giữa Local Edge AI và AWS Serverless Cloud giúp hệ thống vừa duy trì khả năng cảnh báo trực tiếp ngay cả khi kết nối Internet không ổn định, vừa hỗ trợ lưu trữ và truy vấn lịch sử sự kiện tập trung khi có kết nối mạng.

Đặc biệt, việc chỉ đồng bộ dữ liệu sự kiện thay vì video webcam giúp giảm lượng dữ liệu truyền tải và hạn chế rủi ro về quyền riêng tư. Đây là nền tảng để mở rộng hệ thống giám sát tài xế trong tương lai mà không cần thay đổi toàn bộ kiến trúc xử lý tại Edge.
