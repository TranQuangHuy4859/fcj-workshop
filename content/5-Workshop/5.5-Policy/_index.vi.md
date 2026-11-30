---
title: "Chính sách Bảo mật IAM, Quyền riêng tư và Quản trị AWS"
date: 2026-11-29
weight: 5
chapter: false
pre: "<b> 5.5. </b>"
---

Trong một hệ thống giám sát tài xế ứng dụng Trí tuệ nhân tạo và Điện toán đám mây, việc bảo vệ hình ảnh cá nhân của người lái, kiểm soát chặt chẽ quyền truy cập vào cơ sở dữ liệu và quản trị chi phí vận hành là những yêu cầu quan trọng.

Mục này tổng hợp các **Chính sách Bảo mật (Security Policies)**, **Nguyên tắc Quyền riêng tư (Privacy-by-Design)** và **Cơ chế Quản trị (Governance)** được áp dụng xuyên suốt giữa **Luồng 1 (Local Edge AI)** và **Luồng 2 (AWS Serverless Cloud)**.

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/anh15_security.png" alt="Chính sách bảo mật, bảo vệ quyền riêng tư và quản trị hệ thống FCAJ" style="width: 92%; max-width: 1020px; border-radius: 8px;">
  <p><em>Hình 13. Các cơ chế bảo mật, bảo vệ quyền riêng tư và quản trị được áp dụng trong hệ thống FCAJ.</em></p>
</div>

---

## 1. Chính sách Phân quyền Tối thiểu trên AWS IAM (Least-Privilege IAM Policy)

Thay vì cấp quyền quản trị toàn bộ tài khoản (`AdministratorAccess`) cho các thành phần Serverless, mỗi hàm **AWS Lambda** (`DriverEventWriter` và `DriverEventReader`) cùng **Amazon S3 Bucket** đều được giới hạn quyền truy cập theo nguyên tắc **Đặc quyền tối thiểu (Least Privilege)**.

| Thành phần AWS | Chính sách áp dụng (Policy) | Phạm vi tài nguyên (Resource Scope) | Mục đích bảo mật |
|---|---|---|---|
| **Hàm `DriverEventWriter`** | `dynamodb:PutItem`, `dynamodb:UpdateItem` | `arn:aws:dynamodb:ap-southeast-1:*:table/DriverMonitoringEvents` | Cho phép hàm ghi các bản ghi sự kiện vào đúng bảng `DriverMonitoringEvents` |
| **Hàm `DriverEventReader`** | `dynamodb:Query`, `dynamodb:Scan`, `dynamodb:GetItem` | `arn:aws:dynamodb:ap-southeast-1:*:table/DriverMonitoringEvents` | Cho phép đọc dữ liệu phục vụ Web Dashboard mà không cấp quyền xóa bảng |
| **CloudWatch Logging** | `logs:CreateLogGroup`, `logs:CreateLogStream`, `logs:PutLogEvents` | `arn:aws:logs:ap-southeast-1:*:*` | Cho phép Lambda ghi nhật ký thực thi vào CloudWatch Logs |
| **Amazon S3 Bucket Policy** | `s3:GetObject` thông qua CloudFront Origin Access Control (OAC) | `arn:aws:s3:::fcaj-driver-monitoring-phuong2026/*` | Cho phép CloudFront truy xuất tài nguyên Web tĩnh, đồng thời ngăn chặn quyền ghi hoặc xóa trái phép trực tiếp trên S3 |

### Cấu hình JSON của Chính sách IAM (IAM Inline Policy)

Đoạn JSON dưới đây minh họa các quyền truy cập DynamoDB và CloudWatch Logs cần thiết cho Lambda Execution Role:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "LeastPrivilegeDynamoDBAccess",
      "Effect": "Allow",
      "Action": [
        "dynamodb:PutItem",
        "dynamodb:GetItem",
        "dynamodb:Query",
        "dynamodb:Scan",
        "dynamodb:UpdateItem"
      ],
      "Resource": "arn:aws:dynamodb:ap-southeast-1:*:table/DriverMonitoringEvents"
    },
    {
      "Sid": "LeastPrivilegeCloudWatchLogs",
      "Effect": "Allow",
      "Action": [
        "logs:CreateLogGroup",
        "logs:CreateLogStream",
        "logs:PutLogEvents"
      ],
      "Resource": "arn:aws:logs:ap-southeast-1:*:*"
    }
  ]
}
```

Trong quá trình triển khai thực tế, quyền truy cập nên được tách riêng giữa `DriverEventWriter` và `DriverEventReader` để mỗi hàm chỉ nhận những quyền thực sự cần thiết. Chính sách S3 Bucket Policy dành cho CloudFront OAC được cấu hình riêng, không sử dụng chung với Lambda Execution Role.

---

## 2. Nguyên tắc Bảo mật Quyền riêng tư (Privacy-by-Design Policy)

Điểm khác biệt cốt lõi của kiến trúc **FCAJ Hybrid Edge–Cloud** so với các hệ thống camera giám sát truyền thống là việc ưu tiên nguyên tắc **Privacy-by-Design**.

Hệ thống hạn chế tối đa dữ liệu cá nhân được truyền lên Cloud bằng cách xử lý hình ảnh trực tiếp tại Edge và chỉ đồng bộ metadata cần thiết cho hoạt động giám sát.

Các chính sách được áp dụng bao gồm:

1. **Không truyền tải hình ảnh hoặc video gốc lên Cloud**

   Toàn bộ khung hình Webcam (`30 FPS`) được xử lý tạm thời trong bộ nhớ RAM của Laptop thông qua `MediaPipe Face Landmarker` và `MobileNetV3-Small`. Hình ảnh gốc không được truyền lên AWS và được giải phóng khỏi bộ nhớ sau khi xử lý.

2. **Chỉ đồng bộ dữ liệu Metadata sự kiện có dung lượng nhỏ (`~220–300 bytes`)**

   Khi phát hiện hành vi bất thường như buồn ngủ, ngáp hoặc mất tập trung, hệ thống chỉ gửi các metadata sự kiện dạng số, bao gồm:

   - `ear`
   - `mar`
   - `head_yaw`
   - `head_pitch`
   - `severity`
   - `timestamp`

   Các bản ghi sự kiện được truyền đến Amazon API Gateway thông qua kết nối **HTTPS được mã hóa bằng TLS 1.2/1.3**.

3. **Bảo mật thông tin tài khoản và khôi phục OTP**

   - Mật khẩu người dùng không được lưu dưới dạng văn bản thuần (Plaintext). Thay vào đó, mật khẩu được xử lý bằng cơ chế băm mật khẩu một chiều trước khi lưu trữ hoặc đồng bộ.
   - Các thông tin cấu hình nhạy cảm như mật khẩu ứng dụng Gmail SMTP (`SMTP_PASSWORD`) chỉ được lưu trong file `.env` cục bộ.
   - File `.env` được loại trừ khỏi GitHub thông qua `.gitignore` nhằm tránh vô tình công khai thông tin xác thực.

Những biện pháp này giúp hạn chế việc thu thập dữ liệu cá nhân không cần thiết và bảo vệ các thông tin nhạy cảm trong suốt quá trình vận hành hệ thống.

---

## 3. Chính sách Bảo vệ Lưu lượng và Quản trị Chi phí (AWS CloudTrail & AWS Budgets)

Để đảm bảo an toàn vận hành và kiểm soát ngân sách Cloud theo kiến trúc đã đề ra ở mục `5.1`, hệ thống FCAJ áp dụng các cơ chế quản trị sau.

### A. Kiểm soát truy cập liên miền và bắt buộc HTTPS

- **Amazon CloudFront:** Cấu hình `Redirect HTTP to HTTPS` để tự động chuyển hướng các truy cập HTTP sang kết nối HTTPS được mã hóa.
- **Amazon API Gateway:** Cấu hình chỉ cho phép các phương thức HTTP cần thiết: `GET`, `POST` và `OPTIONS`.
- **CORS Headers:** Giới hạn các Header cần thiết trong request, bao gồm `Content-Type`, `Authorization` và `X-Driver-Id`.

Các cấu hình này giúp kiểm soát request liên miền và bảo vệ dữ liệu được truyền giữa trình duyệt và các dịch vụ Cloud.

### B. Ghi vết hoạt động hạ tầng với AWS CloudTrail

**AWS CloudTrail** ghi nhận hoạt động của tài khoản và các API call được thực hiện đối với dịch vụ AWS.

Những thay đổi hạ tầng như chỉnh sửa hàm Lambda, cập nhật cấu hình DynamoDB hoặc thay đổi S3 Bucket Policy có thể được theo dõi thông qua lịch sử sự kiện CloudTrail.

Các bản ghi này hỗ trợ kiểm toán bảo mật, xử lý sự cố và điều tra những thay đổi cấu hình bất thường.

### C. Kiểm soát ngân sách với AWS Budgets

Để hạn chế các chi phí Cloud phát sinh ngoài dự kiến, **AWS Budgets** được sử dụng để thiết lập ngưỡng chi phí hàng tháng.

Ví dụ, có thể cấu hình ngân sách với cảnh báo khi chi phí thực tế hoặc chi phí dự báo vượt quá **`$5.00/tháng`**.

Thông báo qua Email giúp nhóm dự án nhận biết sớm những trường hợp tài nguyên tiêu thụ bất thường và kiểm tra mức sử dụng AWS trước khi chi phí tăng cao.

---

## 4. Tổng kết Kiến trúc Dự án (Conclusion)

Dự án **FCAJ – Driver Drowsiness & Distraction Detection System** kết hợp **Local Edge AI** và **AWS Serverless Cloud** thành một kiến trúc giám sát thống nhất.

**Tại thiết bị biên (Flow 1):**

- Nhận diện trạng thái mắt, chuyển động miệng và tư thế đầu 3D của tài xế theo thời gian thực.
- Phát cảnh báo giọng nói tiếng Việt tức thời với thời gian phản hồi được ghi nhận là `< 30 ms`.
- Duy trì hoạt động phát hiện và cảnh báo cục bộ ngay cả khi không có kết nối Internet.
- Sử dụng bộ đệm sự kiện cục bộ `data/driver_events.json` để lưu giữ dữ liệu khi kết nối Cloud không khả dụng.

**Trên nền tảng AWS Cloud (Flow 2):**

- Tích hợp sáu nhóm dịch vụ AWS: **Amazon DynamoDB, AWS Lambda & IAM, Amazon API Gateway, Amazon CloudWatch, Amazon S3 và Amazon CloudFront**.
- Lưu trữ và truy xuất các sự kiện giám sát tài xế thông qua Backend Serverless.
- Cung cấp lịch sử sự kiện và dữ liệu giám sát tập trung cho Web Dashboard.
- Áp dụng kiểm soát truy cập IAM, giao tiếp HTTPS, ghi vết hoạt động bằng CloudTrail và quản trị chi phí bằng AWS Budgets.

**Kết luận:** Bằng cách kết hợp khả năng xử lý AI thời gian thực tại Edge với hạ tầng AWS Serverless Cloud, FCAJ xây dựng một giải pháp giám sát có sự phân tách rõ ràng giữa phát hiện cục bộ và quản lý dữ liệu tập trung. Các yếu tố bảo vệ quyền riêng tư, kiểm soát truy cập, giám sát vận hành và quản trị chi phí được xem xét xuyên suốt kiến trúc hệ thống.
