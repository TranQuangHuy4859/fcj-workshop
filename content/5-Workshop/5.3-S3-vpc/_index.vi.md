---
title: "Triển khai Local Edge AI"
date: 2026-11-29
weight: 3
chapter: false
pre: "<b> 5.3. </b>"
---
Trong sơ đồ kiến trúc **Hybrid Edge-Cloud** đã phân tích tại Mục 5.1, **Flow 1 – Edge Device / Local (tương ứng từ Bước 1 đến Bước 7)** là thành phần xử lý trí tuệ nhân tạo cốt lõi của toàn bộ hệ thống **FCAJ – Driver Drowsiness & Distraction Detection System**.

Thay vì truyền liên tục luồng video lên Cloud gây độ trễ mạng, tiêu tốn băng thông 4G/5G và tiềm ẩn nguy cơ lộ hình ảnh cá nhân, toàn bộ quá trình được thực thi **100% cục bộ trên thiết bị biên (Edge Device)**.

Quy trình này bao gồm thu nhận khung hình Webcam, nhận diện khuôn mặt, phân loại trạng thái mắt, ước lượng góc đầu 3D và phát âm thanh cảnh báo bằng giọng nói tiếng Việt.

---

## 1. Kiến trúc Phần mềm & Cấu trúc Kho Mã nguồn tại Thiết bị Biên

Toàn bộ mã nguồn của Luồng 1 cùng trọng số mô hình AI đã huấn luyện sẵn (Pretrained Weights) được tối ưu hóa với dung lượng khoảng **9.15 MB** và quản lý tập trung trên GitHub Repository:

**GitHub Repository:** [https://github.com/miphphuong-eng/fcaj-driver-monitoring](https://github.com/miphphuong-eng/fcaj-driver-monitoring)

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/01-github-repository.png" alt="Cấu trúc GitHub Repository dự án FCAJ" style="width: 92%; max-width: 1100px; border-radius: 8px;">
  <p><em>Hình 1 - Cấu trúc 6 thư mục cốt lõi và các kịch bản tự động hóa trong GitHub Repository của dự án FCAJ.</em></p>
</div>

### Giải thích chi tiết 6 thư mục cốt lõi và các thành phần

| Thư mục / Tệp tin | Thành phần chính bên trong | Vai trò trong Luồng 1 (Flow A & Cầu nối Flow B) |
|---|---|---|
| **`backend/`** | `app/main.py`, `app/api/inference.py`, `app/api/auth.py`, `app/api/events.py`, `app/services/driver_state_engine.py` | Máy chủ suy luận cục bộ sử dụng **FastAPI + Uvicorn** (`http://127.0.0.1:8000`), quản lý pipeline AI, bộ máy phân tích hành vi theo thời gian `DriverStateEngine` và cầu nối đồng bộ sự kiện lên AWS Cloud. |
| **`models/`** | `mediapipe/face_landmarker.task`, `pretrained/safedrive/mobilenet_webcam.pth` | Lưu trữ hai mô hình AI chạy Offline tại thiết bị biên: **MediaPipe Face Landmarker** (478 điểm mốc 3D) và **MobileNetV3-Small** (mạng CNN phân loại trạng thái mắt với ảnh `64x64`). |
| **`src/`** | `features/eye_aspect_ratio.py`, `features/head_pose.py`, `pipeline/eye_roi_preprocessor_v2.py` | Các mô-đun trích xuất đặc trưng không gian, bao gồm cắt vùng mắt (Eye ROI), tính EAR, MAR và ước lượng góc Euler 3 chiều (`Pitch`, `Yaw`, `Roll`). |
| **`data/`** | `calibration/head_pose.json`, `driver_events.json`, `users.json`, `features/*.csv` | Lưu dữ liệu hiệu chỉnh góc đầu chuẩn (`0°`), tệp CSV ghi nhận đặc trưng phục vụ nghiên cứu (**Branch C**) và bộ đệm sự kiện ngoại tuyến (**Branch B – Local Event Buffer & Retry**). |
| **`fcaj-driver-monitoring/`** | `src/features/pages/edgeMonitor/`, `src/services/edgeInferenceApi.js`, `src/services/vietnameseVoiceData.js` | Ứng dụng giao diện **React + Vite**, điều khiển Webcam, hiển thị thông tin giám sát thời gian thực và kích hoạt cảnh báo giọng nói tiếng Việt (**Branch A – Local Alert Output**). |
| **`1_INSTALL_FIRST_TIME.bat` & `2_START_ALL_LOCAL.bat`** | Các kịch bản tự động hóa Batch | Tự động khởi tạo môi trường ảo Python (`.venv`), cài đặt thư viện và khởi chạy đồng thời Backend (Port 8000) cùng Frontend (Port 5173) chỉ với một cú nhấp đúp chuột. |

---

## 2. Cơ chế Phối hợp Kép giữa MediaPipe Face Landmarker & MobileNetV3-Small

Điểm khác biệt kỹ thuật quan trọng của hệ thống FCAJ tại **Bước 3 (`AI Core` → `Spatial Feature Extraction`)** là sự kết hợp bổ trợ giữa **Hình học không gian 3D (Geometric Landmarks)** và **Mạng học sâu phân loại ảnh (Deep CNN Classification)**.

### 2.1. MediaPipe Face Landmarker (478 điểm mốc 3D)

MediaPipe chịu trách nhiệm phát hiện các điểm mốc khuôn mặt và trích xuất đặc trưng hình học.

- Trích xuất 478 tọa độ 3 chiều `(x, y, z)` trên khuôn mặt cùng ma trận biến đổi `4x4 Facial Transformation Matrix`.
- Tính toán **EAR (Eye Aspect Ratio)** dựa trên 6 điểm mốc quanh mỗi mắt:
  - Mắt trái: `[362, 385, 387, 263, 373, 380]`
  - Mắt phải: `[33, 160, 158, 133, 153, 144]`
- Tính toán **MAR (Mouth Aspect Ratio)** từ các điểm viền môi `[78, 13, 14, 308]` để đo độ mở miệng và nhận diện hành vi ngáp.
- Giải hệ phương trình ma trận xoay 3D để ước lượng ba góc Euler:
  - **Pitch:** Góc cúi hoặc ngửa đầu.
  - **Yaw:** Góc quay đầu sang trái hoặc phải.
  - **Roll:** Góc nghiêng đầu sang hai bên.

### 2.2. MobileNetV3-Small (`EyeROIPreprocessorV2`)

MobileNetV3-Small bổ trợ cho MediaPipe bằng cách phân loại trạng thái mắt sử dụng Deep Learning.

- Dựa vào tọa độ mắt do MediaPipe phát hiện để cắt riêng hai vùng mắt trái và mắt phải (`crop_scale = 2.5`).
- Chuyển từng ảnh vùng mắt sang ảnh xám `64x64 Grayscale` và chuẩn hóa giá trị pixel về khoảng `[0, 1]`.
- Đưa từng ảnh vùng mắt qua mạng **MobileNetV3-Small** để phân loại thành ba trạng thái:
  - `Open`: Mắt mở.
  - `Half-Open`: Mắt mở hé.
  - `Closed`: Mắt nhắm.
- Trả về xác suất phân loại, bao gồm `closed_prob`, để phục vụ quá trình phân tích hành vi theo thời gian.

### 2.3. Kiểm tra chéo & Phát hiện kính râm (Sunglasses Detection)

Để tăng độ tin cậy trong quá trình nhận diện, hệ thống kết hợp kết quả dự đoán của Deep Learning với các đặc trưng hình học.

- Đo cường độ sáng trung bình của vùng mắt (`eye_luma`) so với khuôn mặt để phát hiện khả năng tài xế đang đeo kính râm tối màu.
- Đối chiếu xác suất trạng thái `Closed` từ MobileNetV3-Small với điều kiện hình học `EAR < 0.195`.
- Kết hợp các tín hiệu này nhằm giảm cảnh báo nhầm về trạng thái nhắm mắt, đặc biệt trong điều kiện ánh sáng khó khăn hoặc khi tài xế đeo kính râm tối màu.

---

## 3. Các Bước Triển khai Thực hành trong Mục 5.3

Quy trình triển khai và kiểm thử Luồng 1 được chia thành hai bước thực hành chi tiết:

### 3.1. Khởi chạy FastAPI Backend & Models AI (MediaPipe + MobileNetV3)

**[5.3.1. Khởi chạy FastAPI Backend & Models AI](5.3.1-create-gwe/)**

Nội dung thực hiện:

- Khởi động máy chủ suy luận AI cục bộ tại cổng `8000`.
- Nạp trọng số các mô hình AI đã huấn luyện vào RAM/GPU.
- Khởi tạo các Worker đồng bộ nền.
- Kiểm tra các API Endpoint thông qua Swagger UI.
- Xác minh dịch vụ suy luận cục bộ hoạt động chính xác.

### 3.2. Nhận diện Webcam, Cảnh báo Giọng nói & Bộ đệm Offline

**[5.3.2. Kiểm thử Webcam, Cảnh báo Giọng nói & Bộ đệm Offline](5.3.2-test-gwe/)**

Nội dung thực hiện:

- Kết nối Webcam với giao diện `Edge Monitor`.
- Kiểm thử quá trình phân tích khuôn mặt và nhận diện hành vi tài xế theo thời gian thực.
- Kiểm tra hoạt động của `DriverStateEngine` và các ngưỡng cảnh báo đã cấu hình.
- Kiểm thử âm thanh cảnh báo giọng nói tiếng Việt thông qua loa máy tính.
- Kiểm tra khả năng lưu trữ sự kiện ngoại tuyến trong `data/driver_events.json`.
- Xác minh cơ chế tự động đồng bộ và gửi lại sự kiện khi kết nối Internet được khôi phục.

---

## 4. Kết luận

Luồng 1 là thành phần xử lý cốt lõi của hệ thống FCAJ – Driver Drowsiness & Distraction Detection System. Thông qua việc kết hợp MediaPipe Face Landmarker và MobileNetV3-Small, hệ thống có thể phân tích các điểm mốc khuôn mặt, phân loại trạng thái mắt, trích xuất đặc trưng không gian và đánh giá hành vi tài xế theo thời gian.

Toàn bộ quá trình suy luận AI và phát cảnh báo quan trọng được thực hiện trực tiếp trên thiết bị biên. Cách tiếp cận này giúp giảm sự phụ thuộc vào kết nối mạng, hạn chế truyền tải dữ liệu và duy trì hoạt động giám sát tài xế ngay cả khi không có kết nối Internet.

Hai bước triển khai thực hành trong mục này sẽ thiết lập Backend cục bộ, khởi tạo các mô hình AI, kết nối Webcam và kiểm chứng chức năng cảnh báo tức thời cũng như bộ đệm sự kiện ngoại tuyến trước khi tích hợp với AWS Cloud.
