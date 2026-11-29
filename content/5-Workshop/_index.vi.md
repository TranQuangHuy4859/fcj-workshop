---
title: "Workshop"
date: 2024-01-01
weight: 5
chapter: false
pre: " <b> 5. </b> "
---


# Xây dựng Hệ thống Phát hiện Buồn ngủ & Mất tập trung của Tài xế (Driver Drowsiness & Distraction Detection)

#### Tổng quan

Hệ thống **Driver Drowsiness & Distraction Detection** kết hợp năng lực suy luận thị giác máy tính độ trễ thấp tại thiết bị biên (**Edge Device / Local**) với hạ tầng lưu trữ, xác thực và giám sát phi máy chủ (**Serverless**) trên **AWS Cloud** (Region `ap-southeast-1` - Singapore).

Trong bài lab này, chúng ta sẽ triển khai hoàn chỉnh kiến trúc lai **Edge-to-Cloud Serverless** đảm bảo quyền riêng tư dữ liệu hình ảnh, cảnh báo âm thanh tức thì không phụ thuộc kết nối mạng và đồng bộ siêu dữ liệu sự kiện an toàn lên đám mây:
+ **FLOW 1 - Edge Device / Local (Local AI Inference & Alerting)** - Thu nhận khung hình từ Webcam qua trình duyệt, xử lý suy luận cục bộ bằng **FastAPI**, **OpenCV**, **MediaPipe Face Landmarker** và **MobileNetV3 Small** để trích xuất các đặc trưng không gian (`EAR`, `MAR`, `Head Pose`) và phân tích trạng thái tài xế theo chuỗi thời gian. Hệ thống phát cảnh báo âm thanh trực tiếp qua loa máy tính (không chờ phản hồi từ AWS), ghi log CSV cục bộ và lưu đệm siêu dữ liệu sự kiện (`event_id`) để gửi và thử lại bất đồng bộ lên Cloud.
+ **FLOW 2 - AWS Cloud (Metadata-only Cloud Synchronization & Cloud Event Management)** - Tiếp nhận và lưu trữ duy nhất siêu dữ liệu sự kiện (khung hình thô và video không bao giờ rời khỏi thiết bị biên) thông qua **Amazon API Gateway** (`POST /events`, `GET /events`), **AWS Lambda** (`Event Writer`, `Event Reader`) và **Amazon DynamoDB**. Giao diện **React Dashboard** được phân phối bảo mật qua **Amazon CloudFront** (tích hợp **Private S3 OAC**, tùy chọn **AWS WAF**) và xác thực người dùng bằng **Amazon Cognito** (`JWT`), đi kèm giám sát và quản trị qua **Amazon CloudWatch**, **AWS CloudTrail** và **AWS Budgets**.

#### Nội dung

1. [Overview (Tổng quan về Workshop)](5.1-Overview/)
2. [Prerequisite (Điều kiện tiên quyết: tài khoản, công cụ, quyền hạn)](5.2-Prerequisite/)
3. [Mô tả kiến trúc chi tiết (Architecture & Data Flow)](5.3-Architecture/)
4. [Các bước triển khai thực hành (Step-by-step Lab Guide)](5.4-Lab-guide/)
5. [Kiểm thử & đo lường (Testing & Validation qua Logs, Metrics, Alerts)](5.5-Testing/)
6. [Dọn dẹp tài nguyên (Clean-up)](5.6-Cleanup/)
7. [Minh chứng sản phẩm chạy thực tế (Demo link / Video)](5.7-Demo/)
