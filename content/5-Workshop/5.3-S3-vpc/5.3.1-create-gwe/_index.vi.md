---
title: "FastAPI AI Backend & Local REST API System"
date: 2026-11-29
weight: 1
chapter: false
pre: "<b> 5.3.1. </b>"
---
Trong bước này, chúng ta sẽ khởi chạy **FastAPI Local Backend** trên Edge Device, tương ứng với **Bước 2, 3 và 4** trong sơ đồ kiến trúc hệ thống. Sau đó, kiểm tra quá trình tải hai mô hình AI **MediaPipe Face Landmarker** và **MobileNetV3-Small** vào bộ nhớ, đồng thời kiểm tra các REST API nội bộ thông qua giao diện **FastAPI Swagger UI**.

---

## 1. Khởi chạy Local AI Inference Server (`run_backend.bat`)

1. Sau khi hoàn tất thiết lập môi trường ban đầu bằng file `1_INSTALL_FIRST_TIME.bat`, mở **Command Prompt (CMD)** tại thư mục gốc của dự án và thực hiện lệnh:

```cmd
cd /d "C:\Users\MINH PHUONG\FCAJ_HANDOVER"
run_backend.bat
```

2. Script `run_backend.bat` sẽ tự động thực hiện các công việc sau:

   - Giải phóng cổng TCP `8000` nếu đang có tiến trình khác sử dụng.
   - Thiết lập biến môi trường `PYTHONPATH` trỏ đến thư mục gốc của dự án.
   - Khởi chạy **Uvicorn ASGI Server**, sử dụng ứng dụng `backend.app.main:app` tại địa chỉ `http://127.0.0.1:8000`.

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/02-fastapi-backend.png" alt="Khởi chạy FastAPI AI Backend trên CMD" style="width: 90%; max-width: 1200px; border-radius: 8px;">
  <p><em>Hình 2 - Giao diện CMD xác nhận MobileNetV3-Small, MediaPipe Face Landmarker và các tiến trình đồng bộ nền đã được khởi chạy thành công trên cổng 8000.</em></p>
</div>

### Các dịch vụ tự động khởi chạy (`startup_event` trong `backend/app/main.py`)

Như minh họa ở **Hình 2**, Backend sẽ khởi tạo bốn dịch vụ chính trong quá trình khởi động:

1. **`MobileNetV3-Small loaded`**: Tải mô hình phân loại trạng thái mắt đã được huấn luyện trước từ file `models/pretrained/safedrive/mobilenet_webcam.pth` vào thiết bị tính toán hiện có (`CUDA GPU` hoặc `CPU`).

2. **`MediaPipe Face Landmarker loaded`**: Khởi tạo mô hình nhận diện 478 điểm mốc khuôn mặt 3D từ file `models/mediapipe/face_landmarker.task`.

3. **`Cloud OTP Relay Worker started`**: Khởi chạy một background daemon thread để kiểm tra phân vùng `__fcaj_otp_queue__` trên AWS DynamoDB mỗi 2 giây. Tiến trình này gửi email chứa mã OTP khôi phục mật khẩu gồm 6 chữ số thông qua Gmail SMTP (`cổng 587 STARTTLS` hoặc `cổng 465 SSL`).

4. **`AWS Offline Event Retry Queue Worker started`**: Khởi chạy một background daemon thread (`ERR-08`) để kiểm tra file `data/driver_events.json` mỗi 5 giây. Tiến trình tự động gửi các sự kiện chưa được đồng bộ (`"synced_to_aws": false`) lên **Amazon API Gateway (`POST /events`)** khi kết nối Internet được khôi phục.

---

## 2. Kiểm tra các Local REST API Endpoint thông qua FastAPI Swagger UI

Sau khi terminal hiển thị thông báo:

```text
Uvicorn running on http://127.0.0.1:8000
```

Mở trình duyệt và truy cập trang tài liệu OpenAPI tương tác tại địa chỉ:

`http://127.0.0.1:8000/docs`

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/03-fastapi-swagger-ui.png" alt="FastAPI Swagger UI trên cổng 8000" style="width: 90%; max-width: 1200px; border-radius: 8px;">
  <p><em>Hình 3 - Giao diện FastAPI Swagger UI hiển thị các Local REST API Endpoint của Luồng 1.</em></p>
</div>

Như minh họa ở **Hình 3**, Local Backend cung cấp ba nhóm API chính:

### 2.1. Nhóm AI Inference (`/api/v1/...`)

- **`POST /api/v1/inference/frame`**
  - **Đầu vào:** Một khung hình webcam định dạng JPEG được trình duyệt gửi lên dưới dạng `multipart/form-data` (**Bước 2**).
  - **Xử lý:** Thực thi hàm `analyze_frame()` thông qua các thành phần `MediaPipeService`, `EyeROIPreprocessorV2`, `MobileNetService` và `HeadPoseService` (**Bước 3**). Kết quả sau đó được chuyển đến bộ xử lý trạng thái theo thời gian thông qua `DriverStateEngine.update()` (**Bước 4**).
  - **Đầu ra (JSON):** Trả về kết quả nhận diện khuôn mặt (`face_detected`), các đặc trưng không gian (`ear_left`, `ear_right`, `ear`, `mar`, `sunglasses_detected`, `eye_luma`), góc tư thế đầu 3D đã hiệu chuẩn (`pitch_deg`, `yaw_deg`, `roll_deg`, `pose_valid`) và trạng thái hành vi theo thời gian:
    - `NORMAL`
    - `DROWSY_CANDIDATE`
    - `DISTRACTION_CANDIDATE`
    - `YAWNING_CANDIDATE`
    - `UNKNOWN`

    Ngoài ra, API còn trả về thời gian duy trì các hành vi (`both_eyes_closed_s`, `yaw_deviation_s`, `pitch_deviation_s`, `high_mar_duration_s`) và độ trễ xử lý (`performance.total_ms`, khoảng 15–25 ms trong điều kiện thử nghiệm).

- **`POST /api/v1/head-pose/calibration/start` và `POST /api/v1/head-pose/calibration/reset`**
  - Thu thập 25 khung hình khuôn mặt hợp lệ khi người lái nhìn thẳng về phía trước.
  - Tính toán tư thế đầu tham chiếu trung tính (`0° Pitch`, `0° Yaw`, `0° Roll`).
  - Lưu dữ liệu hiệu chuẩn vào file `data/calibration/head_pose.json`.

- **`GET /api/v1/models` và `GET /api/v1/system`**
  - Kiểm tra trạng thái tải các mô hình AI (`loaded` hoặc `not_loaded`).
  - Cung cấp thông tin phiên bản PyTorch Runtime và thiết bị phần cứng đang được sử dụng.

- **`POST /api/v1/logging/session/start`, `POST /api/v1/logging/session/stop` và `GET /api/v1/logging/session/summary`**
  - Điều khiển **Branch C (CSV Feature Logger)**.
  - Ghi lại các đặc trưng sinh trắc học theo từng khung hình vào các file CSV trong thư mục `data/features/` để phục vụ phân tích phiên chạy ngoại tuyến.

### 2.2. Nhóm Authentication & Profile (`/api/v1/auth/...`)

- **`POST /api/v1/auth/register` và `POST /api/v1/auth/login`**
  - Xử lý chức năng đăng ký và xác thực tài khoản người lái.
  - Sử dụng cơ chế băm mật khẩu `SHA-256`, kiểm tra Username/Email trùng lặp và cấp JWT session.
  - Hỗ trợ đồng bộ dữ liệu hai chiều với AWS DynamoDB.

- **`POST /api/v1/auth/forgot-password` và `POST /api/v1/auth/confirm-reset-password`**
  - Tạo mã xác minh OTP gồm 6 chữ số.
  - Thiết lập thời hạn hiệu lực của OTP là 10 phút.
  - Gửi mã xác minh trực tiếp đến hộp thư Gmail của người lái.

### 2.3. Nhóm Driver Events Telemetry (`/events`)

- **`POST /events`**
  - Lưu metadata của các sự kiện vi phạm được phát hiện vào bộ đệm nội bộ `data/driver_events.json` (**Bước 7**).
  - Chuyển tiếp dữ liệu JSON qua HTTPS đến **Amazon API Gateway (`POST /events`)** (**Bước 8**).

- **`GET /events?driver_id=<username>&limit=5000`**
  - Lấy lịch sử sự kiện của người lái từ cả bộ đệm nội bộ và AWS Lambda `DriverEventReader`.
  - Hợp nhất và loại bỏ các bản ghi trùng lặp để trả về lịch sử sự kiện đầy đủ của người lái đã xác thực.

---

## 3. Kiểm tra kết quả sau khi khởi chạy

Sau khi Backend khởi động và truy cập được Swagger UI, cần kiểm tra các nội dung sau:

1. Terminal xác nhận cả hai mô hình AI đã được tải thành công.
2. Uvicorn đang chạy tại địa chỉ `http://127.0.0.1:8000`.
3. Trang Swagger UI tại `http://127.0.0.1:8000/docs` có thể truy cập được.
4. Ba nhóm API gồm AI Inference, Authentication & Profile và Driver Events Telemetry được hiển thị.

Các bước kiểm tra này xác nhận Local FastAPI Backend đã sẵn sàng tiếp nhận khung hình webcam, thực hiện suy luận AI, quản lý phiên người lái và xử lý đồng bộ sự kiện.

---

## 4. Kết luận

FastAPI Backend đóng vai trò là lớp Local REST API kết nối giao diện Frontend với hệ thống AI Inference Pipeline. Việc tải MediaPipe Face Landmarker và MobileNetV3-Small vào bộ nhớ cho phép Edge Device xử lý khung hình webcam trực tiếp trên máy tính mà không phụ thuộc vào dịch vụ suy luận AI trên Cloud.

Bên cạnh đó, các background worker hỗ trợ gửi mã OTP và đồng bộ sự kiện ngoại tuyến, giúp hệ thống duy trì những chức năng quan trọng ngay cả khi kết nối mạng tạm thời bị gián đoạn.

Ở bước tiếp theo, chúng ta sẽ kết nối giao diện webcam trên Frontend với các API nội bộ để kiểm tra khả năng giám sát người lái theo thời gian thực và phát cảnh báo bằng giọng nói.
