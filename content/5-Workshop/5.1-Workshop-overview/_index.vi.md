---
title: "Tổng quan hệ thống và kiến trúc"
date: 2026-11-29
weight: 1
chapter: false
pre: "<b> 5.1. </b>"
---

Trước khi triển khai hệ thống trên Edge Device và AWS Management Console, cần hiểu rõ kiến trúc tổng thể của dự án **FCAJ – Driver Drowsiness & Distraction Detection System**.

Hệ thống sử dụng kiến trúc **Hybrid Edge-Cloud**, kết hợp xử lý Trí tuệ nhân tạo (AI) trực tiếp trên thiết bị Edge với các dịch vụ AWS Serverless trên Cloud.

Kiến trúc được chia thành hai luồng xử lý độc lập:

- **Flow 1 – Edge Device / Local:** Xử lý các khung hình từ webcam, nhận diện hành vi của tài xế và phát cảnh báo âm thanh ngay trên máy tính. Luồng này vẫn có thể hoạt động khi không có kết nối Internet.
- **Flow 2 – AWS Cloud:** Tiếp nhận metadata của các sự kiện, lưu trữ lịch sử, xác thực người dùng, cung cấp Dashboard và giám sát hoạt động hệ thống.

Việc tách biệt hai luồng giúp giảm độ trễ cảnh báo, bảo vệ quyền riêng tư và hạn chế lượng dữ liệu truyền lên AWS.

---

## 1. Kiến trúc tổng thể hệ thống

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/fcaj-architecture-diagram.jpg" alt="Sơ đồ kiến trúc FCAJ" style="width: 90%; max-width: 1200px; border-radius: 8px;">
  <p><em>Hình 1 - Kiến trúc Hybrid Edge-Cloud tổng thể của hệ thống Driver Drowsiness & Distraction Detection.</em></p>
</div>

Kiến trúc bao gồm hai khu vực chính: **Flow 1 – Edge Device / Local** ở bên trái và **Flow 2 – AWS Cloud** ở bên phải.

Các bước được đánh số từ (1) đến (17) mô tả toàn bộ vòng đời dữ liệu, bắt đầu từ việc thu thập hình ảnh webcam cho đến khi lịch sử sự kiện được hiển thị trên Dashboard.

### 1.1. Flow A – Xử lý AI cục bộ và cảnh báo tức thời (Bước 1–6)

Đây là luồng xử lý quan trọng nhất của hệ thống. Toàn bộ quá trình phân tích khuôn mặt và nhận diện hành vi tài xế được thực hiện trực tiếp trên máy tính, không phụ thuộc vào kết nối AWS.

**Bước 1 – Thu thập khung hình (Webcam → Browser Camera Capture)**

Webcam liên tục ghi nhận khuôn mặt tài xế theo thời gian thực. Hình ảnh gốc được xử lý cục bộ và không được truyền lên AWS Cloud.

**Bước 2 – JPEG Frames (Browser Camera Capture → FastAPI Local Backend)**

Trình duyệt thu thập các khung hình video và chuyển đổi thành ảnh JPEG trước khi gửi đến Backend cục bộ, được triển khai bằng FastAPI và Uvicorn.

Địa chỉ API cục bộ:

`http://127.0.0.1:8000`

Backend tiếp nhận các khung hình và chuyển dữ liệu đến những thành phần xử lý AI.

**Bước 3 – Trích xuất đặc trưng không gian (AI Core → Spatial Feature Extraction)**

Hệ thống kết hợp các công nghệ Computer Vision và Deep Learning:

- **OpenCV:** Hỗ trợ xử lý hình ảnh và trích xuất vùng quan tâm (Region of Interest).
- **MediaPipe Face Landmarker:** Phát hiện khuôn mặt và trích xuất 478 điểm mốc khuôn mặt 3D.
- **MobileNetV3-Small:** Phân loại độc lập trạng thái mắt trái và mắt phải thành Open, Half-Open hoặc Closed.

Dựa trên các điểm mốc khuôn mặt, hệ thống tính toán ba nhóm đặc trưng không gian:

- **EAR (Eye Aspect Ratio):** Đo độ mở của mắt.
- **MAR (Mouth Aspect Ratio):** Đo độ mở miệng để nhận diện hành vi ngáp.
- **Head Pose (Pitch, Yaw, Roll):** Xác định hướng và chuyển động của đầu theo ba chiều.

**Bước 4 – Phân tích theo thời gian (Spatial Feature Extraction → Driver State Engine)**

Các đặc trưng được trích xuất sẽ được chuyển đến thành phần Spatiotemporal Analysis – Driver State Engine.

Thay vì đánh giá từng khung hình riêng lẻ, hệ thống sử dụng Sliding-Window Rule-based Temporal Engine để theo dõi hành vi liên tục và xác định thời gian duy trì của từng hành vi.

Hệ thống nhận diện các trạng thái sau:

- `NORMAL`: Tài xế đang có hành vi bình thường.
- `DROWSY_CANDIDATE`: Có dấu hiệu buồn ngủ.
- `DISTRACTION_CANDIDATE`: Có dấu hiệu mất tập trung.
- `YAWNING_CANDIDATE`: Có dấu hiệu ngáp.
- `UNKNOWN`: Không đủ thông tin để xác định trạng thái tài xế.

**Bước 5 – Dự đoán và quyết định cảnh báo (Driver State Engine → Local Alert Output)**

Sau khi phân tích hành vi tài xế, Driver State Engine trả về kết quả dự đoán và quyết định cảnh báo cho giao diện Edge Monitor.

Hệ thống đánh giá các ngưỡng an toàn đã cấu hình, bao gồm thời gian nhắm mắt, hành vi ngáp và thời gian quay hoặc cúi đầu.

**Bước 6 – Phát âm thanh cảnh báo (Frontend Local Alert Output → Computer Speaker)**

Khi hành vi nguy hiểm vượt quá ngưỡng đã cấu hình, hệ thống lập tức phát cảnh báo bằng giọng nói tiếng Việt thông qua loa máy tính.

Các ngưỡng tham chiếu hiện tại bao gồm:

- Nhắm mắt liên tục ít nhất 1,4 giây.
- Ngáp với giá trị `MAR ≥ 0.50`.
- Quay đầu hoặc cúi đầu liên tục ít nhất 3,0 giây.

Cảnh báo được tạo trực tiếp trên máy tính mà không cần chờ phản hồi từ AWS Cloud.

Ngoài luồng xử lý chính, hệ thống còn có hai nhánh hoạt động song song:

- **Branch A – Local Alert Output:** Xác định điều kiện cảnh báo và phát âm thanh thông qua loa máy tính.
- **Branch C – CSV Feature Logger:** Ghi lại các đặc trưng ở cấp độ khung hình vào file CSV cục bộ phục vụ nghiên cứu và đánh giá phiên lái xe.

### 1.2. Flow B – Đồng bộ Event Metadata lên AWS (Bước 7–10)

Sau khi phát hiện hành vi bất thường, hệ thống tạo bản ghi sự kiện và đồng bộ metadata lên AWS để quản lý tập trung.

**Bước 7 – Event Metadata (Driver State Engine → Event Buffer & Retry)**

Event Metadata Generator tạo một bản ghi JSON chứa thông tin sự kiện, bao gồm:

- `event_id`: Mã định danh duy nhất của sự kiện.
- `driver_id`: Mã định danh tài xế.
- `event_type`: Loại hành vi được phát hiện.
- `timestamp`: Thời điểm xảy ra sự kiện.
- `duration`: Thời gian duy trì hành vi.
- `alert_triggered`: Trạng thái cảnh báo.
- `source_device`: Thiết bị tạo ra sự kiện.

Sự kiện được đưa vào thành phần Local Event Buffer & Retry để lưu trữ tạm thời.

Nếu kết nối Internet bị gián đoạn, sự kiện vẫn được giữ lại trên máy tính và tự động gửi lại khi kết nối được khôi phục. `event_id` được giữ nguyên nhằm hỗ trợ ngăn chặn các bản ghi trùng lặp.

**Bước 8 – HTTPS POST /events (Local Event Buffer → Amazon API Gateway)**

Edge Device gửi yêu cầu HTTPS POST đến Amazon API Gateway.

Endpoint:

`POST /events`

Chỉ metadata JSON có dung lượng nhỏ được truyền lên AWS. Hình ảnh webcam và video không được tải lên Cloud.

**Bước 9 – POST /events (Amazon API Gateway → AWS Lambda Event Writer)**

Amazon API Gateway tiếp nhận yêu cầu và chuyển tiếp đến Lambda function:

`DriverEventWriter`

Function này xác thực và xử lý sự kiện đầu vào trước khi lưu trữ.

**Bước 10 – Conditional PutItem (AWS Lambda → Amazon DynamoDB)**

`DriverEventWriter` thực hiện các thao tác:

- Kiểm tra tính hợp lệ của metadata đầu vào.
- Kiểm tra mã định danh sự kiện nhằm hạn chế bản ghi trùng lặp.
- Ghi thông tin sự kiện vào DynamoDB.
- Trả về kết quả xử lý thông qua API Gateway.

Các bản ghi sự kiện được lưu trong DynamoDB table:

`DriverMonitoringEvents`

Bảng sử dụng cấu trúc khóa sau:

- Partition Key: `driver_id`.
- Sort Key: `timestamp`.

Cấu trúc này hỗ trợ truy vấn lịch sử sự kiện theo tài xế và thời điểm xảy ra sự kiện.

### 1.3. Flow C – Phân phối Dashboard và xác thực người dùng (Bước 11–13)

Flow C cung cấp giao diện quản lý trên nền tảng web và chức năng xác thực người dùng thông qua các dịch vụ AWS.

**Bước 11 – Load Dashboard (Dashboard User → Amazon CloudFront)**

Người dùng truy cập React Dashboard thông qua Amazon CloudFront.

CloudFront URL hiện tại:

`https://di8pw2yp8likv.cloudfront.net`

CloudFront phân phối giao diện Frontend thông qua giao thức HTTPS.

**Bước 12 – Origin Access Control (CloudFront → Amazon S3)**

CloudFront truy xuất các tài nguyên Frontend tĩnh từ Amazon S3 Private Frontend Assets.

Bucket hiện tại:

`fcaj-driver-monitoring-phuong2026`

Bucket lưu trữ các tài nguyên Frontend, bao gồm:

- `index.html`
- Các file JavaScript trong thư mục `assets/`.
- CSS và các tài nguyên Frontend khác.

S3 bucket được cấu hình ở chế độ private, trong khi CloudFront sử dụng Origin Access Control (OAC) để truy cập nguồn dữ liệu.

**Bước 13 – Đăng nhập và JWT (Dashboard User ↔ Amazon Cognito)**

Amazon Cognito User Pool đảm nhiệm chức năng xác thực người dùng.

Sau khi đăng nhập thành công, hệ thống cấp JWT (JSON Web Token) để xác thực các yêu cầu truy cập vào những API được bảo vệ.

Cognito cũng hỗ trợ khôi phục mật khẩu thông qua mã OTP gồm sáu chữ số theo cấu hình xác thực của ứng dụng.

### 1.4. Flow D – Truy vấn lịch sử sự kiện và phân tích (Bước 14–17)

Flow D cho phép người dùng xem lại các sự kiện đã đồng bộ và theo dõi hành vi tài xế theo thời gian.

**Bước 14 – GET /events + JWT (React Dashboard → Amazon API Gateway)**

Dashboard gửi yêu cầu GET để truy xuất lịch sử sự kiện của một tài xế cụ thể.

Endpoint:

`GET /events?driver_id=<username>`

Yêu cầu gửi kèm JWT để xác thực người dùng.

**Bước 15 – GET /events (Amazon API Gateway → AWS Lambda Event Reader)**

API Gateway chuyển tiếp yêu cầu đến Lambda function:

`DriverEventReader`

Function này tiếp nhận các tham số truy vấn và xử lý việc lấy dữ liệu.

**Bước 16 – Truy vấn theo driver_id và timestamp (Lambda ↔ DynamoDB)**

`DriverEventReader` truy vấn bảng `DriverMonitoringEvents` dựa trên `driver_id`.

Các bộ lọc thời gian và sắp xếp theo timestamp có thể được áp dụng để lấy những sự kiện mới nhất.

**Bước 17 – JSON Response (Amazon API Gateway → React Dashboard)**

Sau khi truy vấn thành công, các bản ghi sự kiện được trả về dưới định dạng JSON thông qua API Gateway.

React Dashboard sử dụng dữ liệu này để hiển thị:

- Lịch sử sự kiện của tài xế.
- Xu hướng hành vi theo thời gian.
- Phân bố các loại vi phạm khác nhau.
- Thống kê cảnh báo.
- Nhật ký sự kiện phục vụ kiểm tra và đánh giá hệ thống.

### 1.5. Monitoring & Observability – Giám sát hệ thống

Bên cạnh bốn luồng xử lý chính, hệ thống sử dụng Amazon CloudWatch để giám sát các thành phần AWS Serverless.

Hai Lambda Log Groups chính bao gồm:

**`/aws/lambda/DriverEventWriter`**

- Ghi nhận các yêu cầu POST `/events` nhận được từ Edge Device.
- Theo dõi quá trình xử lý sự kiện và thao tác ghi dữ liệu vào DynamoDB.
- Giám sát thời gian thực thi, mức sử dụng bộ nhớ và trạng thái hoạt động.

**`/aws/lambda/DriverEventReader`**

- Ghi nhận các yêu cầu GET `/events` từ Cloud Dashboard.
- Theo dõi hoạt động truy xuất dữ liệu và xác định lỗi xử lý.
- Hỗ trợ kiểm tra và giám sát hoạt động hệ thống.

CloudWatch giúp nhà phát triển phát hiện lỗi Backend, theo dõi hiệu suất Lambda và kiểm tra các hoạt động của hệ thống.

### 1.6. Account-Level Governance – Quản trị tài khoản

Hệ thống cũng sử dụng ba dịch vụ AWS phục vụ kiểm soát truy cập, kiểm toán và quản lý chi phí.

- **AWS IAM:** Quản lý quyền giữa các dịch vụ AWS và áp dụng nguyên tắc Least Privilege cho Lambda Execution Roles.
- **AWS CloudTrail:** Ghi nhận các hoạt động quản trị và API events trong AWS Account.
- **AWS Budgets:** Theo dõi chi tiêu và gửi cảnh báo khi chi phí tiến gần hoặc vượt ngưỡng ngân sách đã cấu hình.

---

## 2. Tổng hợp công nghệ sử dụng (Technology Stack)

| Tầng kiến trúc | Công nghệ / Dịch vụ AWS | Chức năng chính |
|---|---|---|
| Edge AI & Computer Vision | Python 3.12, OpenCV, MediaPipe Face Landmarker, MobileNetV3-Small | Phát hiện khuôn mặt, phân loại trạng thái mắt, trích xuất EAR, MAR và Head Pose. |
| Local API & Edge Runtime | FastAPI, Uvicorn, React, Vite, Web Audio | Xử lý AI cục bộ, giao diện Edge Monitor và phát âm thanh cảnh báo. |
| Local Storage & Buffer | CSV, JSON, Local Event Buffer & Retry | Lưu trữ đặc trưng phục vụ nghiên cứu và metadata sự kiện khi mất kết nối mạng. |
| Frontend Delivery | Amazon CloudFront, Amazon S3 | Phân phối React Dashboard thông qua HTTPS. |
| Authentication | Amazon Cognito | Xác thực người dùng, cấp JWT và khôi phục mật khẩu. |
| API Management | Amazon API Gateway (HTTP API) | Tiếp nhận các yêu cầu POST /events và GET /events. |
| Serverless Compute | AWS Lambda | Xử lý lưu trữ và truy xuất sự kiện. |
| Data Storage | Amazon DynamoDB | Lưu trữ metadata sự kiện và lịch sử tài xế. |
| Monitoring | Amazon CloudWatch | Thu thập logs, metrics và lỗi hệ thống. |
| Governance | AWS IAM, CloudTrail, AWS Budgets | Quản lý quyền truy cập, kiểm toán và chi phí AWS. |

---

## 3. Ước tính chi phí (Cost Estimation)

Để đánh giá tính khả thi về mặt tài chính của kiến trúc, nhóm sử dụng **AWS Pricing Calculator** để ước tính chi phí vận hành các dịch vụ AWS được triển khai.

Một quyết định quan trọng trong thiết kế kiến trúc là thực hiện toàn bộ quá trình Computer Vision và AI inference trực tiếp trên Edge Device. AWS Cloud chỉ tiếp nhận metadata của sự kiện thay vì liên tục xử lý và lưu trữ các luồng video.

Do đó, hệ thống không cần duy trì các EC2 instance hoặc GPU Cloud instance hoạt động liên tục cho chức năng giám sát tài xế.

### 3.1. Tổng quan chi phí theo AWS Pricing Calculator

Theo bản ước tính hiện tại, hệ thống được cấu hình tại khu vực **Asia Pacific (Singapore) – `ap-southeast-1`**.

| Hạng mục chi phí | Chi phí ước tính |
|---|---:|
| Chi phí ban đầu (Upfront Cost) | $0.00 |
| Chi phí hàng tháng (Monthly Cost) | $2.60 |
| Tổng chi phí trong 12 tháng | $31.20 |
| Đơn vị tiền tệ | USD |

### 3.2. Chi tiết chi phí hàng tháng

| Dịch vụ AWS | Chi phí hàng tháng (USD) | Chi phí 12 tháng (USD) |
|---|---:|---:|
| Amazon API Gateway | $0.0525 | $0.63 |
| AWS Lambda | $0.05 | $0.60 |
| Amazon DynamoDB On-Demand | $0.31 | $3.72 |
| Amazon S3 Standard | $0.03 | $0.36 |
| Amazon CloudFront | $1.15 | $13.80 |
| Amazon Cognito | $0.00 | $0.00 |
| Amazon CloudWatch | $1.0115 | $12.14 |
| **Tổng cộng (Calculator Estimate)** | **~$2.60** | **$31.20** |

Các cấu hình chính được sử dụng trong bản ước tính bao gồm:

- **API Gateway:** HTTP API, tính toán dựa trên lưu lượng request và các cấu hình API đã thiết lập.
- **Lambda:** Kiến trúc x86, 512 MB ephemeral storage, Buffered Invoke Mode và khoảng 42.000 requests mỗi tháng theo cấu hình Calculator.
- **DynamoDB:** Standard table, On-Demand capacity và khoảng 1 GB dữ liệu lưu trữ.
- **S3:** S3 Standard với khoảng 1 GB dung lượng lưu trữ và các request PUT, GET, LIST đã cấu hình.
- **CloudFront:** Phân phối nội dung và các yêu cầu HTTPS dựa trên lưu lượng truy cập ước tính.
- **Cognito:** Khoảng 20 Monthly Active Users (MAUs).
- **CloudWatch:** Thu thập logs, metrics và giám sát hệ thống.

### 3.3. Đánh giá tối ưu chi phí (Cost Optimization Assessment)

Với chi phí vận hành ước tính khoảng **$2.60 mỗi tháng**, kiến trúc Hybrid Edge-Cloud giúp giảm nhu cầu sử dụng tài nguyên điện toán Cloud liên tục.

Các lợi ích chính bao gồm:

- Không cần duy trì EC2 hoặc GPU Cloud instance hoạt động liên tục để xử lý AI inference từ webcam.
- Hình ảnh và video gốc không được truyền lên AWS, giúp giảm nhu cầu truyền tải dữ liệu.
- Các dịch vụ Serverless xử lý việc tiếp nhận và truy xuất sự kiện mà không cần nhà phát triển quản lý Backend Server.
- Kiến trúc có thể hỗ trợ thay đổi về số lượng người dùng và sự kiện mà không cần quản lý thủ công hạ tầng máy chủ.
- AWS Budgets có thể được sử dụng để theo dõi và kiểm soát chi tiêu.

**Lưu ý:** Các số liệu trên là chi phí ước tính dựa trên cấu hình và giả định sử dụng được nhập vào AWS Pricing Calculator. Đây không phải mức giá cố định hoặc cam kết được sử dụng miễn phí theo Free Tier. Chi phí thực tế có thể thay đổi tùy thuộc vào lưu lượng truy cập, dung lượng lưu trữ, lượng log, AWS Region, thuế áp dụng và điều kiện sử dụng Free Tier.

---

## 4. Kết luận (Conclusion)

Dự án kết hợp xử lý AI cục bộ với các dịch vụ AWS Serverless nhằm xây dựng hệ thống giám sát tài xế có khả năng tiếp tục hoạt động ngay cả khi kết nối Internet không ổn định.

**Luồng Edge AI** đảm nhiệm việc xử lý hình ảnh webcam, phát hiện trạng thái buồn ngủ và mất tập trung của tài xế, đồng thời phát cảnh báo âm thanh ngay trên máy tính. Trong khi đó, **luồng AWS Cloud** quản lý việc đồng bộ metadata sự kiện, lưu trữ lịch sử, xác thực người dùng, phân phối Dashboard và giám sát hệ thống.

Việc tách biệt hai luồng xử lý giúp giảm sự phụ thuộc của hệ thống vào kết nối Cloud đối với các cảnh báo quan trọng, đồng thời vẫn đảm bảo khả năng quản lý và phân tích sự kiện tập trung.

Kiến trúc này tạo nền tảng cho việc triển khai, kiểm thử và mở rộng hệ thống Driver Drowsiness & Distraction Detection System trong các giai đoạn phát triển tiếp theo.
