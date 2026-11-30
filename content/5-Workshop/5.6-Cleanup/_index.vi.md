
---
title: "Dọn dẹp tài nguyên"
date: 2026-11-29
weight: 6
chapter: false
pre: "<b> 5.6. </b>"
---

Sau khi đã hoàn tất triển khai, kiểm thử và nghiệm thu báo cáo dự án **FCAJ – Driver Drowsiness & Distraction Detection System**, nếu bạn không còn nhu cầu duy trì môi trường Demo trên AWS, hãy thực hiện dọn dẹp các tài nguyên theo đúng trình tự dưới đây để đảm bảo **không phát sinh chi phí lưu trữ hoặc duy trì không cần thiết** trên tài khoản AWS.

{{% notice warning %}}
**Lưu ý quan trọng trước khi xóa:**

Nếu báo cáo thực tập của bạn vẫn đang trong thời gian chấm điểm hoặc thuyết trình bảo vệ, **KHÔNG thực hiện bước xóa này** để giảng viên và hội đồng có thể truy cập trực tiếp đường dẫn Demo Live tại:

- **CloudFront:** https://di8pw2yp8likv.cloudfront.net
- **API Gateway:** https://o0ffwvi2v5.execute-api.ap-southeast-1.amazonaws.com

Ngoài ra, vì các dịch vụ AWS trong dự án sử dụng mô hình **Serverless On-Demand / Free Tier**, chi phí khi không có lượt truy cập có thể rất thấp. Tuy nhiên, vẫn có thể phát sinh chi phí từ tài nguyên lưu trữ, log, request hoặc các cấu hình đang hoạt động.
{{% /notice %}}

---

## Thứ tự dọn dẹp chuẩn (Top-Down Teardown)

Để tránh lỗi phụ thuộc tài nguyên (ví dụ: không thể xóa S3 Bucket khi chưa làm rỗng file, hoặc CloudFront vẫn đang liên kết với S3), chúng ta thực hiện dọn dẹp theo thứ tự từ tầng phân phối bên ngoài vào tầng cơ sở dữ liệu bên trong (**Top-Down**):

| Bước | Dịch vụ AWS / Môi trường | Tên tài nguyên cần dọn dẹp | Lưu ý quan trọng |
|---|---|---|---|
| **Bước 1** | **Amazon CloudFront** | Distribution `E1KN2MX5SSCDN2` | Phải chọn **Disable** trước, đợi trạng thái chuyển sang `Deployed` rồi mới nhấn **Delete** |
| **Bước 2** | **Amazon S3** | Bucket `fcaj-driver-monitoring-phuong2026` | Phải chọn **Empty** trước khi nhấn **Delete bucket** |
| **Bước 3** | **Amazon API Gateway** | HTTP API `fcaj-driver-monitoring-api` (`o0ffwvi2v5`) | Xóa HTTP API sẽ gỡ bỏ các Route `/events` và cấu hình CORS |
| **Bước 4** | **AWS Lambda & IAM** | `DriverEventWriter`, `DriverEventReader` và IAM Roles | Xóa hai hàm Lambda, sau đó kiểm tra và xóa Execution Roles tương ứng |
| **Bước 5** | **Amazon DynamoDB** | Bảng `DriverMonitoringEvents` | Kiểm tra và xóa các CloudWatch Alarms liên quan nếu có |
| **Bước 6** | **Amazon CloudWatch** | Log Groups `/aws/lambda/DriverEvent*` và Alarms | Xóa các nhóm log và cảnh báo `FCAJ-*` không còn sử dụng |
| **Bước 7** | **Local Edge Device** | `uvicorn` (Port 8000) và `vite` (Port 5173) | Đóng Terminal để giải phóng Webcam, RAM và CPU |

---

## 1. Vô hiệu hóa và xóa Amazon CloudFront Distribution

1. Mở **Amazon CloudFront Console** → Chọn Distribution **`E1KN2MX5SSCDN2`** (`di8pw2yp8likv.cloudfront.net`).
2. Nhấn nút **Disable** ở góc trên bên phải → Xác nhận **Disable**.
3. Đợi cho đến khi trạng thái triển khai hiển thị `Deployed` và trạng thái phân phối là `Disabled`.
4. Chọn lại Distribution **`E1KN2MX5SSCDN2`** → Nhấn **Delete** → Xác nhận **Delete**.

---

## 2. Làm rỗng (Empty) và xóa Amazon S3 Bucket

1. Mở **Amazon S3 Console** (`ap-southeast-1`) → Chọn Bucket **`fcaj-driver-monitoring-phuong2026`**.
2. Nhấn nút **Empty** → Nhập cụm từ xác nhận `permanently delete` → Nhấn **Empty** để xóa toàn bộ các file tĩnh trong thư mục `dist/`.
3. Quay lại danh sách **Buckets**, chọn **`fcaj-driver-monitoring-phuong2026`** → Nhấn **Delete** → Nhập tên bucket để xác nhận xóa hoàn toàn.

Hoặc thực hiện nhanh bằng lệnh **AWS CLI**:

```bash
aws s3 rb s3://fcaj-driver-monitoring-phuong2026 --force --region ap-southeast-1
```

---

## 3. Xóa Amazon API Gateway HTTP API (`fcaj-driver-monitoring-api`)

1. Mở **Amazon API Gateway Console** (`ap-southeast-1`) → Chọn API **`fcaj-driver-monitoring-api`** (`ID: o0ffwvi2v5`).
2. Chọn API cần xóa → Nhấn **Delete** → Xác nhận thao tác xóa.

Lệnh tương đương trên **AWS CLI**:

```bash
aws apigatewayv2 delete-api --api-id o0ffwvi2v5 --region ap-southeast-1
```

---

## 4. Xóa hai hàm AWS Lambda và IAM Execution Roles

1. Mở **AWS Lambda Console** (`ap-southeast-1`) → Chọn mục **Functions**.
2. Chọn hai hàm **`DriverEventWriter`** và **`DriverEventReader`** → Nhấn **Actions** → **Delete** → Xác nhận xóa.
3. Mở **AWS IAM Console** → Chọn **Roles**.
4. Tìm các Execution Role tương ứng với hai hàm Lambda (`DriverEventWriter-role-*`, `DriverEventReader-role-*`) → Kiểm tra các tài nguyên đang sử dụng Role → Chọn **Delete** nếu không còn được sử dụng.

Lệnh xóa nhanh hai hàm Lambda bằng **AWS CLI**:

```bash
aws lambda delete-function --function-name DriverEventWriter --region ap-southeast-1

aws lambda delete-function --function-name DriverEventReader --region ap-southeast-1
```

---

## 5. Xóa bảng Amazon DynamoDB `DriverMonitoringEvents`

1. Mở **Amazon DynamoDB Console** (`ap-southeast-1`) → Chọn **Tables**.
2. Chọn bảng **`DriverMonitoringEvents`** → Nhấn **Delete**.
3. Nếu xuất hiện tùy chọn **Delete all CloudWatch alarms for DriverMonitoringEvents**, hãy tích chọn nếu bạn muốn xóa các cảnh báo liên quan.
4. Nhập `confirm` và xác nhận thao tác xóa.

Lệnh tương đương trên **AWS CLI**:

```bash
aws dynamodb delete-table --table-name DriverMonitoringEvents --region ap-southeast-1
```

---

## 6. Xóa Amazon CloudWatch Log Groups và CloudWatch Alarms

1. Mở **Amazon CloudWatch Console** (`ap-southeast-1`).

   - Vào **Logs** → **Log groups** → Chọn `/aws/lambda/DriverEventWriter` và `/aws/lambda/DriverEventReader` → Nhấn **Actions** → **Delete log group(s)**.
   - Vào **Alarms** → **All alarms** → Chọn các cảnh báo `FCAJ-*` → Nhấn **Actions** → **Delete**.

Lệnh tương đương trên **AWS CLI**:

```bash
aws logs delete-log-group --log-group-name "/aws/lambda/DriverEventWriter" --region ap-southeast-1

aws logs delete-log-group --log-group-name "/aws/lambda/DriverEventReader" --region ap-southeast-1
```

---

## 7. Dừng các tiến trình Local Edge AI trên máy tính cá nhân

Tại máy tính Local Edge, nhấn tổ hợp phím **`Ctrl + C`** trên hai cửa sổ Command Prompt đang chạy Backend (`Port 8000`) và Frontend (`Port 5173`).

Nếu cần dừng tiến trình Backend bằng Windows Command Prompt, có thể sử dụng:

```cmd
taskkill /F /IM uvicorn.exe /T
```

Đối với Frontend Vite, sử dụng `Ctrl + C` tại Terminal đang chạy Frontend để kết thúc tiến trình.

---

Chúc mừng bạn đã hoàn thành toàn bộ bài thực hành triển khai hệ thống **FCAJ – Hybrid Edge AI & AWS Serverless Driver Drowsiness and Distraction Monitoring System**!
