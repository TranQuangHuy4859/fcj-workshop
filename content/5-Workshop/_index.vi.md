---
title: "Workshop"
date: 2026-11-29
weight: 5
chapter: false
pre: "<b> 5. </b>"
---

# HỆ THỐNG PHÁT HIỆN TÀI XẾ BUỒN NGỦ & MẤT TẬP TRUNG (FCAJ)

## Tổng quan

Trong bài thực hành Workshop này, bạn sẽ xây dựng và triển khai hoàn chỉnh hệ thống **FCAJ – Phát hiện Tài xế Buồn ngủ & Mất tập trung theo Thời gian thực (Driver Drowsiness & Distraction Detection System)** theo kiến trúc **Hybrid Edge–Cloud**, kết hợp xử lý **Trí tuệ nhân tạo tại biên (Local Edge AI)** với **6 Dịch vụ Đám mây Không máy chủ (AWS Serverless Cloud)** tại khu vực **Asia Pacific (Singapore) – `ap-southeast-1`**.

Hệ thống vận hành qua hai luồng xử lý độc lập nhưng phối hợp chặt chẽ:

- **Luồng 1 – Triển khai Local Edge AI**: Thu nhận luồng video Webcam 30 FPS trực tiếp trên thiết bị biên (Laptop/PC), trích xuất 478 điểm mốc khuôn mặt 3D (`EAR`, `MAR`, `3D Head Pose: Pitch, Yaw, Roll`) bằng **MediaPipe Face Landmarker** kết hợp phân loại trạng thái mắt bằng **PyTorch MobileNetV3-Small** trên máy chủ **FastAPI** cục bộ (`< 30 ms`). Hệ thống phát **cảnh báo giọng nói tiếng Việt tức thời** và lưu bộ đệm ngoại tuyến `data/driver_events.json` giúp hoạt động 100% ngay cả khi mất kết nối Internet.
- **Luồng 2 – Triển khai 6 Dịch vụ AWS Serverless Cloud**: Đồng bộ gói dữ liệu Metadata sự kiện JSON siêu nhẹ (`~220–300 bytes/sự kiện`, tuyệt đối không tải video hay hình ảnh thô lên Cloud theo nguyên tắc *Privacy-by-Design*) lên đám mây AWS thông qua **Amazon API Gateway**, **AWS Lambda & AWS IAM**, **Amazon DynamoDB**, **Amazon CloudWatch**, **Amazon S3** và **Amazon CloudFront HTTPS**.

---

## Nội dung thực hành (Content)

1. [5.1. Tổng quan hệ thống và kiến trúc](5.1-workshop-overview/)
2. [5.2. Điều kiện tiên quyết](5.2-prerequiste/)
3. [5.3. Luồng 1 – Triển khai Local Edge AI](5.3-s3-vpc/)
   - [5.3.1. Khởi chạy FastAPI AI Backend & Hệ thống REST API](5.3-s3-vpc/5.3.1-create-gwe/)
   - [5.3.2. Nhận diện Webcam thời gian thực, Cảnh báo giọng nói & Bộ đệm Offline](5.3-s3-vpc/5.3.2-test-gwe/)
4. [5.4. Luồng 2 – Triển khai 6 Dịch vụ AWS Cloud](5.4-s3-onprem/)
   - [5.4.1. Amazon DynamoDB – Tạo bảng DriverMonitoringEvents](5.4-s3-onprem/5.4.1-prepare/)
   - [5.4.2. AWS Lambda & IAM – Tạo hàm Writer/Reader & Phân quyền](5.4-s3-onprem/5.4.2-create-interface-enpoint/)
   - [5.4.3. Amazon API Gateway & CloudWatch – Cấu hình HTTP API, CORS & Alarms](5.4-s3-onprem/5.4.3-test-endpoint/)
   - [5.4.4. Amazon S3 & CloudFront – Lưu trữ Web & Phân phối HTTPS](5.4-s3-onprem/5.4.4-dns-simulation/)
5. [5.5. Chính sách Bảo mật IAM, Quyền riêng tư & Quản trị AWS](5.5-policy/)
6. [5.6. Dọn dẹp tài nguyên](5.6-cleanup/)
