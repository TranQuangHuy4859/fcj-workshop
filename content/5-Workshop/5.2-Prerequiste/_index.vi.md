---
title: "Điều kiện tiên quyết"
date: 2026-11-29
weight: 2
chapter: false
pre: "<b> 5.2. </b>"
---
Trước khi triển khai và kiểm thử **FCAJ – Driver Drowsiness & Distraction Detection System**, chúng ta cần chuẩn bị môi trường phát triển cho cả **Flow 1 (Local Edge AI)** và **Flow 2 (AWS Serverless Cloud)**. Quá trình này bao gồm kiểm tra các công cụ runtime cục bộ, clone mã nguồn dự án, xác minh các model AI đã huấn luyện trước, cài đặt các thư viện cần thiết và chuẩn bị tài khoản AWS tại khu vực **Asia Pacific (Singapore) – `ap-southeast-1`**.

---

## 1. Yêu cầu phần cứng và phần mềm cho Local Edge

Vì ứng dụng Edge thực hiện suy luận Computer Vision theo thời gian thực ngay trên máy tính (`< 30 ms` cho mỗi khung hình) để phát cảnh báo giọng nói tiếng Việt tức thời mà không cần gửi video gốc lên Cloud, máy tính Edge (Laptop/PC) cần có các công cụ sau:

| Thành phần | Phiên bản yêu cầu | Vai trò trong hệ thống FCAJ |
|---|---|---|
| **Hệ điều hành** | Windows 10 / 11 (64-bit), macOS hoặc Ubuntu 22.04+ | Môi trường chạy AI Server cục bộ và trình duyệt |
| **Webcam Hardware** | Camera tích hợp Laptop hoặc USB Webcam (`720p/1080p @ 30 FPS`) | Thu nhận luồng hình ảnh khuôn mặt người lái theo thời gian thực (`Step 1`) |
| **Python Runtime** | `Python 3.10 – 3.12` cùng `pip` và `venv` | Chạy FastAPI, Uvicorn, OpenCV, MediaPipe và PyTorch MobileNetV3 |
| **Node.js & npm** | `Node.js >= 18.x / 20.x LTS` | Build và chạy giao diện giám sát `React 19 + Vite` |
| **Git Client** | `Git >= 2.40` (Git Bash / Command Prompt) | Clone mã nguồn dự án và các file AI Model |
| **Trình duyệt Web** | Google Chrome hoặc Microsoft Edge | Hỗ trợ WebRTC (`getUserMedia`), Web Audio API và MediaPipe WASM |

### Kiểm tra phiên bản Runtime đã cài đặt

Mở **Command Prompt (CMD)** và thực hiện các lệnh sau để kiểm tra Python, Node.js, npm và Git đã được cài đặt đúng trên máy tính hay chưa:

```cmd
python --version
node --version
npm --version
git --version
```

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/prereq-1-cmd-tools.png" alt="Kiểm tra phiên bản Python, Node.js, npm và Git trên CMD" style="width: 88%; max-width: 950px; border-radius: 8px;">
  <p><em>Hình 1 - Kiểm tra phiên bản Python, Node.js, npm và Git đã được cài đặt trên Edge Device.</em></p>
</div>

---

## 2. Clone Project Repository và kiểm tra cấu trúc thư mục

Mã nguồn chuẩn của dự án (khoảng **9.15 MB**) được lưu trữ trên GitHub. Mở **Git Bash** hoặc **CMD** và clone Repository về máy tính:

```bash
git clone https://github.com/miphphuong-eng/fcaj-driver-monitoring.git
cd fcaj-driver-monitoring
ls -la
```

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/prereq-2-git-clone.png" alt="Clone FCAJ Repository và hiển thị các thư mục chính trong Git Bash" style="width: 90%; max-width: 1000px; border-radius: 8px;">
  <p><em>Hình 2 - Cấu trúc thư mục làm việc sau khi clone Project Repository bằng Git Bash.</em></p>
</div>

Workspace bao gồm sáu thư mục chính và các script hỗ trợ khởi chạy tự động:

- **`backend/`**: Chứa FastAPI Server, bộ xử lý quy tắc theo thời gian `DriverStateEngine` và cầu nối đồng bộ dữ liệu với AWS DynamoDB.
- **`models/`**: Lưu trữ các trọng số mô hình đã huấn luyện trước của **MediaPipe Face Landmarker** và **MobileNetV3-Small**.
- **`src/`**: Chứa các module trích xuất đặc trưng không gian (**EAR**, **MAR**, **3D Head Pose** và `EyeROIPreprocessorV2`).
- **`data/`**: Lưu cấu hình hiệu chuẩn tư thế đầu trung tính (`calibration/head_pose.json`), tài khoản người dùng (`users.json`), log phiên nghiên cứu dạng CSV (`features/`) và bộ đệm sự kiện ngoại tuyến (`driver_events.json`).
- **`fcaj-driver-monitoring/`**: Chứa ứng dụng Frontend `React 19 + Vite` và các file âm thanh cảnh báo tiếng Việt `.mp3` được tích hợp sẵn.
- **`1_INSTALL_FIRST_TIME.bat` và `2_START_ALL_LOCAL.bat`**: Các script tự động cài đặt dependencies và khởi chạy hệ thống cục bộ chỉ với một lần chạy.

---

## 3. Kiểm tra các Pretrained Edge AI Model Checkpoints (`models/`)

Trước khi khởi chạy Inference Server, cần xác minh hai file mô hình Deep Learning đã được đặt đúng trong thư mục `models/`:

1. **`models/mediapipe/face_landmarker.task` (~3.6 MB):** Gói mô hình Google MediaPipe Face Landmarker dùng để phát hiện khuôn mặt và trích xuất **478 điểm mốc khuôn mặt 3D**, cùng với `4x4 Facial Transformation Matrix`.
2. **`models/pretrained/safedrive/mobilenet_webcam.pth` (~6.0 MB):** Checkpoint PyTorch **MobileNetV3-Small**, được huấn luyện để phân loại ảnh vùng mắt trái/phải kích thước `64x64` thành ba trạng thái `Open`, `Half-Open` và `Closed`.

Sử dụng lệnh sau để kiểm tra các file model trên Windows:

```cmd
dir /s "C:\Users\MINH PHUONG\FCAJ_HANDOVER_final\models"
```

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/prereq-3-ai-models.png" alt="Kiểm tra các file trọng số MediaPipe và MobileNetV3 trong thư mục models" style="width: 90%; max-width: 1000px; border-radius: 8px;">
  <p><em>Hình 3 - Kiểm tra hai checkpoint MediaPipe Face Landmarker (.task) và MobileNetV3-Small (.pth) trong thư mục models/.</em></p>
</div>

---

## 4. Cài đặt Python và Node.js Dependencies

### 4.1. Cài đặt các thư viện Backend và Frontend

Chạy file **`1_INSTALL_FIRST_TIME.bat`** hoặc thực hiện các lệnh bên dưới để tạo môi trường Python ảo (`.venv`), cài đặt các thư viện AI Backend từ `requirements.txt` (`fastapi`, `uvicorn`, `torch`, `torchvision`, `mediapipe`, `opencv-python`, `numpy`, `pydantic`) và cài đặt các package cho React Frontend:

```bash
python -m venv .venv
.venv\Scripts\activate
pip install --upgrade pip
pip install -r requirements.txt

cd fcaj-driver-monitoring
npm install
```

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/prereq-4-pip-npm-install.png" alt="Cài đặt Python requirements và dependencies cho FCAJ AI Backend" style="width: 90%; max-width: 1000px; border-radius: 8px;">
  <p><em>Hình 4 - Cài đặt các thư viện Python cần thiết (FastAPI, PyTorch, MediaPipe, OpenCV, Uvicorn) cho môi trường Local Edge.</em></p>
</div>

### 4.2. Kiểm tra quá trình cài đặt

Sau khi cài đặt dependencies, kiểm tra các thư viện Python đã có sẵn:

```bash
pip list
```

Tại thư mục Frontend, kiểm tra các npm packages đã được cài đặt:

```bash
npm list --depth=0
```

Nếu các lệnh chạy hoàn tất mà không xuất hiện lỗi, những dependencies chính của Python Backend và React Frontend đã sẵn sàng cho các bước triển khai tiếp theo.

---

## 5. Chuẩn bị tài khoản AWS Cloud và Region triển khai (`ap-southeast-1`)

Đối với **Flow 2 – AWS Serverless Cloud**, đăng nhập vào **[AWS Management Console](https://console.aws.amazon.com/)** và chuyển Region đang sử dụng tại thanh điều hướng góc trên bên phải sang **Asia Pacific (Singapore) – `ap-southeast-1`**.

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/prereq-5-aws-region.png" alt="AWS Management Console được cấu hình tại Region Singapore ap-southeast-1" style="width: 92%; max-width: 1100px; border-radius: 8px;">
  <p><em>Hình 5 - Lựa chọn Region Asia Pacific (Singapore) ap-southeast-1 trên AWS Management Console để triển khai sáu dịch vụ Serverless.</em></p>
</div>

### Tổng quan dịch vụ AWS và các yêu cầu bảo mật

- **Sáu dịch vụ AWS cần triển khai trong Flow 2:** **Amazon DynamoDB**, **AWS Lambda** (kết hợp **AWS IAM Execution Roles**), **Amazon API Gateway**, **Amazon S3**, **Amazon CloudFront** và **Amazon CloudWatch**.
- **Các nguyên tắc bảo mật:** Áp dụng IAM Least Privilege, sử dụng HTTPS thông qua CloudFront để hỗ trợ quyền truy cập camera và âm thanh của trình duyệt, đồng thời chỉ truyền **JSON metadata** (khoảng 220 bytes/event) nhằm bảo vệ quyền riêng tư của người lái.

Sau khi hoàn tất kiểm tra các điều kiện cần thiết cho môi trường Local và Cloud, chúng ta đã sẵn sàng chuyển sang **Mục 5.3** để khởi chạy và kiểm thử **Flow 1 – Local Edge AI**.
