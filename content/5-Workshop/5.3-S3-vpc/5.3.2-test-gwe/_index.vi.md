---
title: "Real-Time Webcam Inference, Voice Alerting & Offline Event Buffer"
date: 2026-11-29
weight: 2
chapter: false
pre: "<b> 5.3.2. </b>"
---
Sau khi FastAPI AI Backend đã chạy trên cổng `8000`, chúng ta sẽ khởi chạy **React Web Frontend** để kiểm tra **Bước 5 và Bước 6 (Branch A – Local Alert Output)**, đồng thời kiểm tra **Bước 7 (Branch B – Local Event Buffer & Retry)** trong kiến trúc hệ thống.

---

## 1. Vận hành giao diện `FCAJ Edge Monitor`

1. Mở cửa sổ **CMD** thứ hai, di chuyển đến thư mục Frontend `fcaj-driver-monitoring` và khởi chạy Vite Development Server:

```cmd
cd /d "C:\Users\MINH PHUONG\fcaj-driver-monitoring"
npm run dev
```

2. Mở trình duyệt và truy cập `http://localhost:5173` (hoặc sử dụng CloudFront HTTPS endpoint toàn cục `https://di8pw2yp8likv.cloudfront.net`). Đăng nhập bằng tài khoản người lái, chọn **Edge Monitor** ở thanh điều hướng bên trái và nhấn **Start Camera**.

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/04-edge-monitor-dashboard.png" alt="Giao diện FCAJ Edge Monitor nhận diện webcam thời gian thực" style="width: 90%; max-width: 1200px; border-radius: 8px;">
  <p><em>Hình 4 - FCAJ Edge Monitor phân tích luồng webcam trực tiếp theo thời gian thực, hiển thị EAR, MAR, tư thế đầu 3D (Pitch/Yaw), trạng thái Local Alert Output và thông tin giám sát Edge Watchdog.</em></p>
</div>

### Các thẻ thông tin sinh trắc học và Edge Watchdog theo thời gian thực (Hình 4)

- **Thẻ `Eye Aspect Ratio (EAR)`:** Hiển thị giá trị EAR trung bình của hai mắt (ví dụ: `0.342` khi mắt mở), đồng thời hiển thị kết quả phân loại riêng cho mắt trái và mắt phải từ MobileNetV3-Small (`Left: 0.284 (Half-Open) | Right: 0.399 (Open)`).

- **Thẻ `Mouth Aspect Ratio (MAR)`:** Hiển thị tỷ lệ mở miệng được tính toán từ các điểm mốc môi bên trong của MediaPipe (ví dụ: `0.158` khi miệng đóng và tăng lên `>= 0.50` khi ngáp).

- **Thẻ `Head Pose & Gaze`:** Hiển thị các góc Euler 3D theo thời gian thực. Trong đó, `Pitch` thể hiện độ nghiêng đầu theo chiều dọc và `Yaw` thể hiện góc quay đầu theo chiều ngang (ví dụ: `Pitch: -1.9° | Yaw: -21.9°`, `Pose Valid`). Người lái có thể nhấn **Recalibrate Head Pose** bất cứ lúc nào để hiệu chuẩn lại tư thế đầu trung tính với các góc tham chiếu `0°`.

- **Thẻ `Local Alert Output`:** Hiển thị trạng thái hiện tại của hệ thống âm thanh nội bộ, bao gồm `Audio Active`, `Testing Beep`, `Muted (1m)`, `Audio Blocked` hoặc nội dung cảnh báo tiếng Việt đang được phát.

- **Các bảng `Edge Watchdog` và `Local Events`:** Theo dõi trạng thái kết nối Backend (`API ONLINE`), độ rõ của hình ảnh (`Lens Clarity: Clear 98%`), tình trạng camera bị che khuất, phát hiện kính râm (`FA-08`) và ghi nhận các lần chuyển đổi trạng thái hành vi theo thời gian thực.

---

## 2. Quy tắc nhận diện hành vi theo không gian và thời gian (`DriverStateEngine`) & Cảnh báo giọng nói tiếng Việt

Tại **Bước 4, 5 và 6**, thay vì phát cảnh báo dựa trên nhiễu của một khung hình đơn lẻ, `DriverStateEngine` đánh giá thời gian duy trì của hành vi trong một cửa sổ thời gian trượt (sliding temporal window). Sau khi xác định hành vi đạt ngưỡng, hệ thống phát **các câu cảnh báo tiếng Việt được tích hợp sẵn dưới dạng file `.mp3` trực tiếp trong ứng dụng Client** thông qua loa máy tính.

| Hành vi người lái & Trạng thái | Ngưỡng kích hoạt trong `DriverStateEngine` | Cơ chế hạn chế cảnh báo sai | Nội dung cảnh báo giọng nói tiếng Việt |
|---|---|---|---|
| **1. Buồn ngủ – Nhắm mắt (`DROWSY_CANDIDATE`)** | Cả hai mắt đóng (`EAR < 0.195`, được xác nhận bởi MobileNetV3) liên tục trong **≥ 1.4 giây**. | **Dừng cảnh báo ngay khi mở mắt:** Engine kiểm tra `EAR` trên từng frame. Ngay khi người lái mở mắt (`EAR >= 0.195`), cảnh báo giọng nói sẽ dừng ngay lập tức. | 🔊 *"Cảnh báo! Bạn đang buồn ngủ, hãy tỉnh táo ngay!"* |
| **2. Buồn ngủ – Ngáp (`YAWNING_CANDIDATE`)** | Miệng mở với **`MAR >= 0.50`** liên tục trong **≥ 0.70 giây**. | **Bù trừ Pitch khi hạ hàm và xử lý trường hợp che miệng (`FA-09`):** Khi miệng mở (`MAR >= 0.42`), chuyển động hàm dưới được loại khỏi phép tính độ lệch `Pitch` để tránh nhầm hành vi ngáp với nhìn xuống. Hệ thống cũng duy trì trạng thái ngáp trong `1.2s` nếu người lái dùng tay che miệng. | 🔊 *"Cảnh báo! Bạn đang buồn ngủ, hãy tỉnh táo ngay!"* |
| **3. Mất tập trung – Quay đầu trái/phải (`DISTRACTION_CANDIDATE`)** | Góc quay đầu theo phương ngang **`|Yaw| >= 19.5°`** liên tục trong **≥ 3.0 giây**. | **Lọc hành vi nhìn gương chiếu hậu (`FA-06`):** Khoảng chờ 3 giây cho phép người lái quan sát gương chiếu hậu hoặc gương bên trong thời gian ngắn mà không kích hoạt cảnh báo mất tập trung sai. | 🔊 *"Bạn đang mất tập trung, vui lòng nhìn thẳng phía trước."* |
| **4. Mất tập trung – Nhìn lên/xuống (`DISTRACTION_CANDIDATE`)** | Góc nghiêng đầu theo phương dọc **`|Pitch| >= 11.5°`**, khi miệng đóng (`MAR < 0.42`), duy trì trong **≥ 3.0 giây**. | Phân biệt hành vi nhìn điện thoại hoặc gật đầu kéo dài với những lần liếc nhìn lên/xuống trong thời gian ngắn. | 🔊 *"Bạn đang mất tập trung, vui lòng nhìn thẳng phía trước."* |
| **5. Camera bị che khuất / Lỗi phần cứng (`OCCLUDED / FAULT`)** | Không phát hiện khuôn mặt trong **≥ 2.5 giây**, webcam bị ngắt kết nối bất ngờ (`ERR-01`) hoặc Backend mất kết nối (`ERR-04`). | Tự động chuyển sang **In-Browser MediaPipe WASM Fail-safe Engine** và hiển thị banner chẩn đoán màu đỏ để thông báo lỗi nghiêm trọng trên giao diện. | 🔊 *"Cảnh báo sự cố kết nối thiết bị."* |

---

## 3. Kiểm tra Local Event Buffer và Offline Retry Queue (`data/driver_events.json`)

Như thể hiện trong **Bước 7 (Branch B – Local Event Buffer & Retry)** và **Bước 8 (HTTPS POST /events)**, mỗi khi hệ thống xác nhận một hành vi vi phạm:

1. Cảnh báo giọng nói nội bộ được phát ngay lập tức qua loa máy tính mà không cần chờ phản hồi từ Cloud (**Branch A**).
2. `Event Metadata Generator` tạo một bản ghi JSON gọn nhẹ và lưu vào `data/driver_events.json` (**Branch B**), sau đó gửi dữ liệu bất đồng bộ đến **Amazon API Gateway (`POST /events`)**.

Mở file `C:\Users\MINH PHUONG\FCAJ_HANDOVER\data\driver_events.json` để kiểm tra các sự kiện đã được ghi nhận:

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/05-local-event-buffer.png" alt="Local Event Buffer driver_events.json" style="width: 90%; max-width: 1200px; border-radius: 8px;">
  <p><em>Hình 5 - Local Event Buffer `data/driver_events.json` lưu metadata JSON gọn nhẹ (khoảng 220 bytes mỗi sự kiện) cùng trạng thái đồng bộ `"synced_to_aws": true`.</em></p>
</div>

### Các đảm bảo kiến trúc được kiểm tra trong Hình 5

- **Privacy-by-Design (`AWS-18` – Không tải ảnh/video gốc lên Cloud):** Mỗi bản ghi trong `driver_events.json` chỉ chứa các trường dữ liệu dạng văn bản và số liệu telemetry như `id`, `time`, `timestamp`, `driverId`, `category`, `violationType`, `severity`, `edgeIntervention`, `ear`, `mar`, `pitch` và `yaw`. Hình ảnh webcam gốc và luồng video không rời khỏi Edge Device.

- **Khả năng hoạt động ngoại tuyến và đồng bộ lại an toàn (`ERR-08`):**
  - Khi có Internet, sự kiện được gửi đến AWS API Gateway (`POST /events`) và đánh dấu **`"synced_to_aws": true`** sau khi đồng bộ thành công.
  - Khi mất kết nối Internet, các sự kiện mới được lưu tạm trong bộ đệm nội bộ với trạng thái **`"synced_to_aws": false`**.
  - Khi kết nối được khôi phục, `AWS Offline Event Retry Queue Worker` ở Backend và `online` event listener ở Frontend sẽ thử gửi lại các bản ghi đang chờ đến **Amazon DynamoDB**, sử dụng ID sự kiện ban đầu (`id`) để hỗ trợ cơ chế retry và hạn chế tạo bản ghi trùng lặp.

---

## 4. Kiểm tra kết quả sau khi khởi chạy

Sau khi khởi chạy Frontend và bật webcam, cần kiểm tra các nội dung sau:

1. Trang **Edge Monitor** có thể truy cập webcam và hiển thị luồng video trực tiếp.
2. Các thẻ thông tin sinh trắc học hiển thị EAR, MAR và tư thế đầu theo thời gian thực.
3. Hệ thống âm thanh nội bộ hiển thị trạng thái hiện tại và phát cảnh báo giọng nói tiếng Việt phù hợp khi hành vi đạt ngưỡng.
4. Bảng `Local Events` ghi nhận các lần chuyển đổi trạng thái hành vi.
5. Các sự kiện đã xác nhận được ghi vào file `data/driver_events.json`.
6. Khi mất kết nối mạng, sự kiện mới vẫn được lưu trong bộ đệm nội bộ và có thể được gửi lại sau khi kết nối được khôi phục.

Các bước kiểm tra này xác nhận Edge Device có thể thực hiện suy luận AI tại máy, phát cảnh báo âm thanh tức thời và lưu giữ metadata sự kiện mà không phụ thuộc hoàn toàn vào kết nối Cloud.

---

## 5. Kết luận

React Frontend kết nối giao diện webcam với FastAPI AI Backend, cung cấp khả năng theo dõi trạng thái người lái theo thời gian thực. `DriverStateEngine` đánh giá hành vi trong một khoảng thời gian để giảm cảnh báo sai, trong khi hệ thống âm thanh nội bộ phát cảnh báo tiếng Việt trực tiếp thông qua loa máy tính.

Local Event Buffer bổ sung một lớp đảm bảo độ tin cậy bằng cách lưu metadata sự kiện trước khi đồng bộ lên AWS. Nhờ đó, hệ thống Edge vẫn có thể tiếp tục phát hiện và ghi nhận sự kiện ngay cả khi kết nối Internet tạm thời bị gián đoạn.

Sự kết hợp của các thành phần này hoàn thiện luồng giám sát và cảnh báo tại Edge trước khi hệ thống chuyển sang giai đoạn xử lý và đồng bộ sự kiện trên Cloud.
