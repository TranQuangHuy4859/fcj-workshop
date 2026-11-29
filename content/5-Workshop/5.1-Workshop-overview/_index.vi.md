---
title : "Tổng quan về Workshop"
date : 2024-01-01
weight : 1
chapter : false
pre : " <b> 5.1. </b> "
---

#### Giới thiệu về Kiến trúc Lai Edge-to-Cloud Serverless

+ **Suy luận AI tại thiết bị biên (Edge AI Inference)** cho phép xử lý luồng video từ webcam ngay trên máy cục bộ với độ trễ cực thấp. Cơ chế này giúp phát cảnh báo an toàn tức thì ngay cả khi mất kết nối Internet, đồng thời bảo vệ quyền riêng tư tuyệt đối vì khung hình thô (raw frames) không bao giờ rời khỏi thiết bị.
+ **Hạ tầng đám mây phi máy chủ (AWS Cloud Serverless)** đóng vai trò tiếp nhận, lưu trữ tập trung siêu dữ liệu sự kiện (metadata-only), xác thực truy cập và cung cấp giao diện giám sát lịch sử. Toàn bộ hệ thống vận hành theo mô hình trả phí theo lượt sử dụng thực tế, không dùng máy chủ ảo hay dịch vụ suy luận đám mây nặng nề như EC2, ECS, Fargate hay SageMaker.

#### Tổng quan về workshop

Trong workshop này, bạn sẽ xây dựng và kết nối hai luồng xử lý chính trên AWS Region **ap-southeast-1 (Singapore)**:

+ **"FLOW 1 - Edge Device / Local"** đảm nhiệm thu nhận hình ảnh và nhận diện trạng thái tài xế theo thời gian thực tại máy cục bộ. Trình duyệt gửi khung hình JPEG từ Webcam tới **FastAPI Local Backend** chạy **OpenCV**, **MediaPipe Face Landmarker** và **MobileNetV3 Small** để trích xuất các đặc trưng không gian (`EAR`, `MAR`, `Head Pose`: Pitch, Yaw, Roll). Bộ máy phân tích không-thời gian (**Driver State Engine**) đánh giá chuỗi khung hình để phân loại trạng thái (`NORMAL`, `DROWSY_CANDIDATE`, `DISTRACTION_CANDIDATE`, `WARNING_CANDIDATE`, `UNKNOWN`). Khi đạt ngưỡng cảnh báo, hệ thống phát âm thanh ngay lập tức qua loa máy tính (không chờ phản hồi từ AWS), xuất nhật ký CSV cục bộ và đóng gói siêu dữ liệu kèm mã định danh duy nhất `event_id` vào bộ đệm ngoại tuyến (**Local Event Buffer & Retry**) để đồng bộ lên Cloud.
+ **"FLOW 2 - AWS Cloud"** chịu trách nhiệm lưu trữ siêu dữ liệu sự kiện, kiểm soát xác thực và hiển thị báo cáo trên giao diện web. Siêu dữ liệu từ thiết bị biên được gửi qua **Amazon API Gateway** (`POST /events`) tới **AWS Lambda (Event Writer)** để ghi vào **Amazon DynamoDB**. Ở phía quản trị, người dùng truy cập **React Dashboard** thông qua **Amazon CloudFront** (kết nối **Private S3 Bucket** bằng **OAC** và tùy chọn bảo vệ biên với **AWS WAF**), đăng nhập qua **Amazon Cognito User Pool** để nhận mã **JWT** và truy vấn lịch sử qua `GET /events` thông qua **AWS Lambda (Event Reader)**. Toàn bộ luồng vận hành được giám sát và kiểm toán bởi **Amazon CloudWatch**, **AWS IAM**, **AWS CloudTrail** và **AWS Budgets**.

#### Các nguyên lý thiết kế cốt lõi (Key Design Guarantees)

+ **Bảo mật dữ liệu hình ảnh**: Khung hình webcam thô và video luôn nằm tại thiết bị biên; chỉ siêu dữ liệu sự kiện được gửi lên AWS.
+ **Cảnh báo độc lập với trạng thái mạng**: Đồng bộ đám mây không bao giờ chặn luồng cảnh báo âm thanh cục bộ; các yêu cầu gửi lỗi được lưu đệm và thử lại tự động với cùng `event_id`.
+ **Tối ưu chi phí Serverless**: Không triển khai EC2, ECS, Fargate, SageMaker hay suy luận AI trên Cloud.

![overview](/images/5-Workshop/5.1-Overview/diagram1.png)
