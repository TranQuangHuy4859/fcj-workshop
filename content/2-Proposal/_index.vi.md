---
title: "Bản đề xuất"
date: 2026-11-16
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# Driver Drowsiness and Distraction Detection

Đề xuất dự án thực tập FCAJ

### 1. Tổng quan bài toán và giải pháp

Buồn ngủ và mất tập trung trong khi lái xe có thể biểu hiện qua nhắm mắt kéo dài, ngáp hoặc quay đầu khỏi hướng di chuyển. Giám sát thủ công liên tục không khả thi; xử lý toàn bộ video trên cloud còn làm tăng phụ thuộc vào đường truyền, độ trễ và lưu lượng dữ liệu.

Nhóm xây dựng hệ thống phát hiện dấu hiệu buồn ngủ và mất tập trung bằng webcam. Computer Vision và AI được chạy cục bộ trên thiết bị Edge để cảnh báo tức thời. AWS Cloud tiếp nhận metadata sự kiện, lưu trữ lịch sử và phục vụ dashboard. Video gốc không cần gửi lên AWS để suy luận.

---

### 2. Mục tiêu và phạm vi

* Phát hiện các dấu hiệu nhắm mắt kéo dài, ngáp và quay/nghiêng đầu kéo dài dựa trên đặc trưng khuôn mặt cùng ngưỡng thời gian.
* Cảnh báo tại Edge bằng thông báo trực quan và âm thanh tiếng Việt mà không chờ kết nối cloud.
* Lưu metadata sự kiện, đồng bộ lên AWS khi có mạng và hỗ trợ xem lịch sử, thống kê trên dashboard React.
* Sử dụng Cognito/JWT trong luồng xác thực cloud theo cấu hình triển khai; phân biệt với cơ chế đăng nhập local/custom còn tồn tại trong mã nguồn.

Phạm vi hiện tại tập trung vào một phiên webcam và phân tích khuôn mặt trên máy cục bộ. Gaze Direction chưa phải tiêu chí cảnh báo chính thức. Dự án chưa đưa ra cam kết thay thế thiết bị an toàn đạt chứng nhận hoặc bảo đảm phát hiện mọi tình huống nguy hiểm.

---

### 3. Vấn đề cần giải quyết

* Nhận diện dấu hiệu nguy cơ theo thời gian, tránh cảnh báo sai vì nháy mắt hoặc chuyển động đầu ngắn.
* Duy trì suy luận và cảnh báo khi Internet gián đoạn, đồng thời tránh mất thông tin sự kiện trước khi đồng bộ.
* Cung cấp dữ liệu sự kiện có cấu trúc để truy vấn, đối chiếu và tổng hợp trên dashboard.
* Phân biệt quyền truy cập dashboard cloud với cơ chế thử nghiệm local; kiểm soát quyền truy cập dữ liệu qua cấu hình AWS.

---

### 4. Kiến trúc giải pháp sơ bộ

Luồng Edge: Webcam → React client → FastAPI → OpenCV + MediaPipe Face Landmarker + MobileNetV3-Small + Head Pose/Temporal Rules → cảnh báo tại chỗ → Local Event Buffer.

Luồng Cloud: Local Event Buffer → Amazon API Gateway (HTTP API) → AWS Lambda Event Writer → Amazon DynamoDB → API Gateway/Lambda Event Reader → Dashboard React. Frontend được phân phối qua Amazon CloudFront với Amazon S3 làm origin; kiến trúc đề xuất sử dụng OAC để hạn chế truy cập trực tiếp vào bucket.

Tại Edge, MediaPipe cung cấp landmarks để tính EAR (mắt), MAR (miệng), tư thế đầu; MobileNetV3-Small phân tích ảnh mắt. Driver State Engine kết hợp tín hiệu và khoảng thời gian duy trì để quyết định trạng thái. Khi có nguy cơ, ứng dụng phát âm thanh tiếng Việt và tạo sự kiện. Dữ liệu được lưu cục bộ; source có hàng đợi đồng bộ lại phía trình duyệt và worker retry phía FastAPI. Chỉ metadata (event_id, driver_id, loại sự kiện, thời gian, mức độ, EAR/MAR và hành động cảnh báo) được gửi lên AWS.

Cloud sử dụng API Gateway, Lambda và DynamoDB để ghi/đọc sự kiện. Cognito/JWT thuộc luồng xác thực cloud đã triển khai theo thông tin nhóm cung cấp; cần đối chiếu authorizer và endpoint thực tế. CloudWatch được đưa vào phần theo dõi log và vận hành. IAM quản lý quyền tài nguyên; CloudTrail, Budgets là công cụ quản trị và AWS WAF là lựa chọn bổ sung. Các cơ chế Conditional PutItem, JWT Authorizer trên từng endpoint và CloudWatch alarms cần kiểm tra bằng cấu hình AWS, không thể kết luận đầy đủ chỉ từ source React/FastAPI.

---

### 5. Kế hoạch và timeline thực hiện

Lộ trình triển khai dự án bám sát kế hoạch thực tập 11 tuần, từ **21/09/2026 đến 30/11/2026**.

* **Giai đoạn 1 – Nền tảng AWS và xây dựng pipeline Edge cơ bản (Tuần 1–6 ｜ 21/09/2026 – 30/10/2026)**
  * Thực hành với các dịch vụ nền tảng trên AWS (VPC, EC2, S3, DynamoDB, IAM, CloudWatch) và mô hình serverless.
  * Xây dựng pipeline Edge ban đầu với webcam và OpenCV. Dùng MediaPipe Face Landmarker (478 landmarks) để lấy các điểm mốc phục vụ tính EAR, MAR và ước lượng tư thế đầu (Head Pose). Dùng MobileNetV3-Small để phân tích ảnh mắt, khảo sát hướng nhìn (Gaze Direction) và xây dựng DriverStateEngine để phân tích tín hiệu theo thời gian.

* **Giai đoạn 2 – Thiết kế kiến trúc và hoàn thiện đề xuất (Tuần 7 ｜ 02/11/2026 – 06/11/2026)**
  * Chốt phạm vi đề tài Driver Drowsiness & Distraction Detection theo hướng Hybrid Edge AI + AWS Serverless.
  * Hoàn thiện sơ đồ kiến trúc 10 giai đoạn, thiết kế luồng xác thực và dữ liệu, đồng thời lập dự toán chi tiết bằng AWS Pricing Calculator (2,60 USD/tháng).

* **Giai đoạn 3 – Triển khai AWS Cloud, hoàn thiện Edge và kiểm thử (Tuần 8–9 ｜ 09/11/2026 – 20/11/2026)**
  * Triển khai và cấu hình các dịch vụ AWS cho môi trường dự án ở khu vực ap-southeast-1, gồm DynamoDB, Cognito, Lambda (DriverEventWriter và DriverEventReader), API Gateway, S3 (private), CloudFront (OAC), CloudWatch, IAM, CloudTrail và AWS Budgets.
  * Hoàn thiện bộ đệm sự kiện cục bộ (Local Event Buffer) và cơ chế thử lại sau 5 giây, tinh chỉnh ngưỡng của DriverStateEngine và đánh giá độ ổn định của nhánh thử nghiệm Gaze Direction.
  * Kiểm thử độ chính xác nhận diện ở nhiều điều kiện ánh sáng và góc camera, đồng thời kiểm tra khả năng đồng bộ dữ liệu sau khi kết nối Internet được khôi phục.

* **Giai đoạn 4 – Tổng hợp báo cáo và demo dự án (Tuần 10–11 ｜ 23/11/2026 – 30/11/2026)**
  * Hoàn thiện tài liệu trên trang báo cáo, demo luồng dữ liệu từ Edge lên Cloud và dọn dẹp tài nguyên AWS sau khi hoàn thành.

---

### 6. Bảng dự toán ngân sách và chi phí Cost Estimation

Dự toán theo AWS Pricing Calculator, khu vực Asia Pacific (Singapore), dựa trên cấu hình và quy mô demo được cung cấp. Các số dưới đây là ước tính, không phải hóa đơn đã phát sinh.

| Dịch vụ | USD/tháng | USD/12 tháng |
| --- | --- | --- |
| Amazon API Gateway | 0,05 | 0,63 |
| AWS Lambda | 0,05 | 0,60 |
| Amazon DynamoDB | 0,31 | 3,72 |
| Amazon S3 Standard | 0,03 | 0,36 |
| Amazon CloudFront | 1,15 | 13,80 |
| Amazon Cognito | 0,00 | 0,00 |
| Amazon CloudWatch | 1,01 | 12,14 |
| TỔNG THEO CALCULATOR (làm tròn) | 2,60 | 31,20 |

Chi phí ban đầu: 0 USD. Giả định nổi bật gồm 42.000 lượt gọi Lambda/tháng, 1 GB lưu trữ DynamoDB, 1 GB S3, 5 GB dữ liệu CloudFront truyền ra Internet/tháng và 20 người dùng hoạt động/tháng trên Cognito. Tổng các dòng hiển thị có thể chênh nhẹ do Calculator làm tròn từng mục độc lập. Chưa bao gồm thuế, thiết bị Edge, chi phí phát triển hoặc lưu lượng vượt giả định.

---

### 7. Rủi ro và phương án giảm thiểu

| Rủi ro | Ảnh hưởng | Phương án giảm thiểu |
| --- | --- | --- |
| Ánh sáng kém, che mặt, kính mắt, góc camera | Độ chính xác giảm, báo sai hoặc bỏ sót | Kiểm thử trên nhiều điều kiện; hiệu chỉnh ngưỡng EAR/MAR và thời gian |
| Mất Internet hoặc gửi lỗi | Sự kiện không lên cloud ngay | Lưu đệm tại Edge, retry khi có mạng; kiểm thử khởi động lại và gửi trùng |
| Sự kiện bị ghi trùng | Sai thống kê hoặc trùng lịch sử | Sử dụng event_id, rà cơ chế idempotency trong Lambda/DynamoDB |
| Cấu hình JWT/IAM chưa đúng | Lộ dữ liệu hoặc truy cập sai quyền | Kiểm thử Cognito/JWT Authorizer và chính sách IAM trên endpoint thực tế |
| Chi phí vượt dự tính | Ngân sách demo tăng | Giám sát CloudWatch, đối chiếu mức sử dụng với Calculator và thiết lập ngân sách phù hợp |
