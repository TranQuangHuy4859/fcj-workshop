---
title: "Bản đề xuất"
date: 2026-11-29
weight: 2
chapter: false
pre: "<b> 2. </b>"
---

## FCAJ – Hệ thống phát hiện tài xế buồn ngủ và mất tập trung theo thời gian thực
### Nền tảng an toàn tài xế và giám sát sự kiện kết hợp Edge AI với AWS Serverless Cloud

---

## 1. Tóm tắt dự án

### 1.1. Giới thiệu

**FCAJ – Driver Drowsiness & Distraction Detection System** được đề xuất nhằm biến camera giám sát thông thường thành hệ thống an toàn tài xế chủ động, xử lý theo thời gian thực và hạn chế truyền dữ liệu nhạy cảm lên cloud. Bằng cách kết hợp **AI xử lý cục bộ tại Edge (Luồng 1)** với **hạ tầng AWS Serverless Cloud (Luồng 2)** ở khu vực **Asia Pacific (Singapore) – `ap-southeast-1`**, hệ thống phát hiện sớm dấu hiệu mệt mỏi (nhắm mắt kéo dài, ngáp) và mất tập trung (quay hoặc nghiêng đầu) từ webcam 30 FPS.

Khi hành vi rủi ro vượt ngưỡng thời gian, ứng dụng Edge phát **cảnh báo giọng nói tiếng Việt (độ trễ cục bộ được đặt mục tiêu `< 30 ms`)** để nhắc tài xế tỉnh táo và tập trung, kể cả khi không có Internet. Đồng thời, **metadata sự kiện dạng JSON (`~220–300 byte/sự kiện`, không chứa ảnh hay video gốc)** được lưu đệm tại máy rồi đồng bộ bất đồng bộ lên **Amazon DynamoDB** qua **Amazon API Gateway** và **AWS Lambda**. Dữ liệu được hiển thị trên dashboard **React 19 + Vite** phân phối bằng **Amazon CloudFront HTTPS**.

### 1.2. Vai trò người dùng

- **Tài xế (người dùng thiết bị Edge):** Đăng nhập, hiệu chuẩn tư thế đầu trung tính (`0°`), sử dụng **Edge Monitor** với webcam và các chỉ số `EAR`, `MAR`, `Pitch`, `Yaw`, `Roll`, nhận cảnh báo giọng nói tiếng Việt và xem lại các phiên giám sát an toàn cá nhân.
- **Người quản lý đội xe / giám sát an toàn (người dùng dashboard cloud):** Truy cập dashboard HTTPS trên CloudFront (các trang `Dashboard`, `Cloud Sync`, `Event History`, `Analytics`) để theo dõi sự kiện vi phạm đã đồng bộ, phân tích xu hướng rủi ro theo giờ/ngày, lọc loại vi phạm và xuất nhật ký kiểm tra (`CSV/JSON`).

### 1.3. Phạm vi chức năng

- Đăng ký tài xế, xác thực thông tin đăng nhập bằng `SHA-256`, quản lý phiên và khôi phục mật khẩu bằng OTP 6 chữ số gửi qua Gmail SMTP, kết hợp đồng bộ tài khoản với AWS DynamoDB.
- Thu hình webcam thời gian thực 30 FPS và suy luận thị giác máy tính kết hợp **Google MediaPipe Face Landmarker** (478 điểm mốc 3D và ma trận biến đổi 4 × 4) với **PyTorch MobileNetV3-Small** (phân loại trạng thái mắt từ ảnh 64 × 64).
- Tính toán **EAR**, **MAR** và **tư thế đầu 3D (`Pitch`, `Yaw`, `Roll`)**; hỗ trợ hiệu chuẩn tư thế trung tính bằng một thao tác và bù sai lệch góc cúi đầu do chuyển động hàm khi ngáp.
- **Hệ thống cảnh báo giọng nói tiếng Việt nhiều cấp** (mục tiêu phản hồi `< 30 ms`) và dừng cảnh báo tức thời (mục tiêu `0 ms`) khi mắt mở lại (`EAR >= 0.195`); có **Edge Watchdog** phát hiện lỗi thiết bị.
- Lưu đệm sự kiện khi ngoại tuyến (`data/driver_events.json`) và tự động thử đồng bộ lại bằng tiến trình nền (`ERR-08`) sau khi Internet phục hồi.
- API ghi sự kiện (`POST /events`) và truy vấn lịch sử (`GET /events`) sử dụng **API Gateway**, **Lambda (`DriverEventWriter`, `DriverEventReader`)** và **DynamoDB (`DriverMonitoringEvents`)**.
- Dashboard tương tác, trang **Event History** (lọc, tìm kiếm, xuất `CSV/JSON`) và **Analytics** (biểu đồ xu hướng tuần, tỷ lệ các loại vi phạm và hồ sơ rủi ro 24 giờ), được lưu trữ trên **S3** và phân phối qua **CloudFront HTTPS**.
- Ghi log, theo dõi chỉ số hoạt động và quản lý chi phí tập trung bằng **CloudWatch** và **AWS Budgets**.

### 1.4. Giới hạn phạm vi đề xuất

Giai đoạn dự án 10 tuần tập trung hoàn thiện nền tảng **Edge–Cloud kết hợp Web và FastAPI**, chạy trên máy trạm Edge Windows/macOS/Linux với webcam USB hoặc tích hợp (`720p/1080p @ 30 FPS`) và backend AWS Serverless tại `ap-southeast-1`. Những hạng mục như điều khiển bất động hóa ECU qua CAN-bus, chế tạo camera hồng ngoại nhìn đêm, ứng dụng iOS/Android thuần và DynamoDB Global Tables đa vùng Active-Active được dành cho các giai đoạn mở rộng tương lai.

---

## 2. Mục tiêu dự án

### 2.1. Mục tiêu tổng quát

Thiết kế, xây dựng và triển khai **hệ thống FCAJ phát hiện tài xế buồn ngủ và mất tập trung kết hợp Edge–Cloud** nhằm góp phần phòng tránh tai nạn liên quan đến mệt mỏi qua cảnh báo giọng nói AI cục bộ với mục tiêu dưới 30 ms, đồng thời cung cấp giám sát sự kiện và phân tích tập trung trên AWS theo hướng bảo vệ quyền riêng tư, có thể mở rộng và chi phí thấp (`~2,60 USD/tháng`).

### 2.2. Mục tiêu cụ thể

- Thực hiện suy luận điểm mốc khuôn mặt và trạng thái mắt theo thời gian thực trên laptop CPU/GPU thông thường, với mục tiêu độ trễ mỗi khung hình dưới `25–30 ms`.
- Phát hiện **nhắm mắt kéo dài** (`EAR < 0.195` trong ít nhất 1,4 giây), **ngáp** (`MAR >= 0.50` trong ít nhất 0,70 giây) và **mất tập trung theo tư thế đầu** (`|Yaw| >= 19.5°` hoặc `|Pitch| >= 11.5°` khi miệng đóng, duy trì ít nhất 3,0 giây).
- Loại bỏ cảnh báo cúi đầu giả do ngáp bằng quy tắc bù ảnh hưởng của chuyển động hàm (`MAR >= 0.42`).
- Phát cảnh báo giọng nói tiếng Việt lập tức và dừng ngay (`0 ms` theo mục tiêu) khi tài xế quay lại trạng thái an toàn.
- Đặt mục tiêu **duy trì 100% chức năng cảnh báo cục bộ khi mất mạng** nhờ `data/driver_events.json` và tự động đồng bộ lại lên cloud khi có kết nối.
- Bảo vệ quyền riêng tư ngay từ thiết kế bằng cách chỉ truyền metadata JSON nhỏ (`~220–300 byte`) thay vì luồng video gốc lên AWS.
- Triển khai backend AWS hoàn toàn theo mô hình serverless (**DynamoDB, Lambda, IAM, API Gateway, S3, CloudFront, CloudWatch**) tại `ap-southeast-1` với chi phí tối ưu.

### 2.3. Tiêu chí hoàn thành

| Hạng mục | Kết quả cần đạt |
| :--- | :--- |
| **Edge AI (Luồng 1)** | Webcam 30 FPS → suy luận `MediaPipe + MobileNetV3` → `DriverStateEngine` theo thời gian → cảnh báo giọng nói tiếng Việt (`< 30 ms`) và bộ đệm JSON cục bộ. |
| **Đồng bộ cloud (Luồng 2)** | Ghi `POST /events` và đọc `GET /events` bất đồng bộ tự động (tối đa `5.000` bản ghi) qua API Gateway, Lambda và DynamoDB. |
| **Bảo mật và quyền riêng tư** | CloudFront HTTPS cho quyền truy cập webcam qua WebRTC, IAM theo nguyên tắc quyền tối thiểu, băm mật khẩu `SHA-256`, không tải ảnh gốc lên AWS. |
| **Triển khai cloud** | Ứng dụng web tại **CloudFront (`https://di8pw2yp8likv.cloudfront.net`)**, với S3, API Gateway (`o0ffwvi2v5`), Lambda và DynamoDB. |
| **Vận hành và chi phí** | Nhóm log CloudWatch (`/aws/lambda/DriverEventWriter`, `/aws/lambda/DriverEventReader`), CloudWatch Alarms và AWS Budgets dưới `5 USD/tháng`. |

---

## 3. Phát biểu bài toán

### 3.1. Độ trễ và chi phí băng thông cao khi truyền video hoàn toàn lên cloud

Truyền video liên tục 30 FPS từ phương tiện tới máy chủ GPU trên cloud có thể tạo ra độ trễ mạng khứ hồi `300–1.500 ms` và tiêu thụ nhiều GB dữ liệu di động mỗi giờ. Trong tình huống ngủ gật ngắn khi xe chạy tốc độ cao, chậm trễ một giây có thể gây hậu quả nghiêm trọng. **FCAJ** giải quyết vấn đề bằng cách thực hiện toàn bộ suy luận thị giác máy tính tại Edge (mục tiêu `< 30 ms`).

### 3.2. Mất khả năng bảo vệ khi không có mạng

Xe có thể đi qua đường hầm, đèo núi hoặc vùng nông thôn có sóng di động không ổn định. Hệ thống AI phụ thuộc hoàn toàn vào cloud sẽ bị gián đoạn khi ngoại tuyến. **FCAJ** tách cảnh báo an toàn cục bộ khỏi kết nối cloud, lưu sự kiện trong `data/driver_events.json` và tự đồng bộ lại khi có mạng.

### 3.3. Lo ngại về quyền riêng tư đối với camera trong xe

Tài xế có thể lo ngại việc video khoang lái liên tục được tải lên kho lưu trữ bên ngoài. **FCAJ** áp dụng nguyên tắc **Privacy-by-Design**: khung hình webcam được xử lý trong RAM của thiết bị Edge và chỉ metadata số (`EAR`, `MAR`, `Yaw`, `Pitch`, `severity`, `timestamp`) được lưu trên **DynamoDB**.

### 3.4. Cảnh báo sai do cử động bình thường và ngáp

Bộ phát hiện chỉ dùng ngưỡng ở một khung hình có thể báo sai khi tài xế chớp mắt, liếc gương trong thời gian ngắn hoặc mở miệng ngáp khiến cằm hạ xuống và làm lệch góc Pitch. **FCAJ** kết hợp `DriverStateEngine` theo cửa sổ thời gian (nhắm mắt `1,4 s`, quay đầu `3,0 s`) với quy tắc giảm ảnh hưởng của chuyển động hàm khi ngáp.

### 3.5. Chi phí hạ tầng cố định cao của máy chủ cloud truyền thống

Duy trì máy chủ GPU EC2 24/7 (`g4dn.xlarge`, khoảng `380 USD/tháng` theo giả định trong đề xuất) và cơ sở dữ liệu quan hệ quản lý (`Amazon RDS`) có thể gây lãng phí cho luồng sự kiện không liên tục. **FCAJ** sử dụng kiến trúc **AWS Serverless** gồm **API Gateway + Lambda + DynamoDB On-Demand + S3 + CloudFront**, với chi phí cloud dự kiến khoảng **`2,60 USD/tháng`**.

### 3.6. Hạn chế bảo mật webcam và âm thanh trong trình duyệt

Trình duyệt hiện đại thường chặn `navigator.mediaDevices.getUserMedia` trên website `HTTP` không an toàn. **FCAJ** phân phối ứng dụng React bằng **CloudFront với HTTPS/SSL/TLS**, hỗ trợ việc cấp quyền camera và sử dụng Web Audio API trên các thiết bị.

---

## 4. Kiến trúc giải pháp

**FCAJ** dùng **kiến trúc kết hợp Edge–Cloud hai luồng**, tách suy luận AI yêu cầu phản hồi nhanh tại **thiết bị Edge cục bộ (Luồng 1)** khỏi lưu trữ sự kiện, phân tích và phân phối website trên **AWS Serverless Cloud (Luồng 2)** ở Singapore (`ap-southeast-1`).

### 4.1. Nguyên tắc thiết kế

- **Cảnh báo ưu tiên tại Edge:** Chạy suy luận nặng (`MediaPipe + MobileNetV3`) trên máy cục bộ nhằm phát giọng nói cảnh báo với mục tiêu `< 30 ms`, không phụ thuộc Internet.
- **Bảo mật quyền riêng tư:** Loại bỏ khung hình gốc sau khi trích xuất đặc trưng và chỉ gửi khoảng `220–300 byte` metadata JSON qua HTTPS lên AWS.
- **Hoạt động ngoại tuyến và retry tránh ghi trùng:** Lưu sự kiện chưa đồng bộ trong `data/driver_events.json` khi mất mạng và tự gửi lại khi kết nối khôi phục.
- **Cloud Serverless trả phí theo mức sử dụng:** Sử dụng **API Gateway HTTP API**, **Lambda (`Python 3.12`)** và **DynamoDB On-Demand** để hạn chế chi phí máy chủ nhàn rỗi.
- **Quyền tối thiểu và phân phối HTTPS:** Giới hạn IAM Execution Role của Lambda vào `DriverMonitoringEvents` và CloudWatch Logs; phân phối website qua **CloudFront HTTPS** với **S3** làm origin.

### 4.2. Các thành phần của hệ thống

| Thành phần | Vai trò trong FCAJ |
| :--- | :--- |
| **Edge AI Vision Engine (Luồng 1)** | **Python 3.12, FastAPI, OpenCV, Google MediaPipe Face Landmarker, PyTorch MobileNetV3-Small**: trích xuất 478 điểm mốc 3D, phân loại ảnh mắt 64 × 64, tính `EAR`, `MAR` và `3D Head Pose`. |
| **Temporal Driver State Engine (Luồng 1)** | Đánh giá các ngưỡng thời gian (nhắm mắt `1,4 s`, ngáp `0,70 s`, mất tập trung do quay đầu `3,0 s`), bù sai lệch góc Pitch khi ngáp và ghi đặc trưng nghiên cứu CSV cùng sự kiện vào `data/driver_events.json`. |
| **Frontend Dashboard và giao diện cảnh báo** | SPA **React 19 + Vite** gồm `Edge Monitor` có webcam trực tiếp, cảnh báo giọng nói tiếng Việt dạng Base64, `Edge Watchdog`, `Dashboard`, `Event History`, các biểu đồ `Analytics`. |
| **Amazon CloudFront (Dịch vụ AWS 1)** | CDN toàn cầu (`Distribution ID: E1KN2MX5SSCDN2` → `https://di8pw2yp8likv.cloudfront.net`), chuyển hướng HTTP sang HTTPS, dùng OAC. |
| **Amazon S3 (Dịch vụ AWS 2)** | Bucket riêng tư (`fcaj-driver-monitoring-phuong2026`) lưu bản React đã build (`dist/`, `index.html`, `assets/`, `audio/`). |
| **Amazon API Gateway (Dịch vụ AWS 3)** | HTTP API quản lý (`fcaj-driver-monitoring-api`, `ID: o0ffwvi2v5`) với `POST /events`, `GET /events`, hỗ trợ CORS `OPTIONS`. |
| **AWS Lambda và IAM (Dịch vụ AWS 4)** | Hai hàm serverless Python 3.12 (`DriverEventWriter`, `DriverEventReader`) với IAM Execution Role theo nguyên tắc quyền tối thiểu. |
| **Amazon DynamoDB (Dịch vụ AWS 5)** | Bảng NoSQL serverless (`DriverMonitoringEvents`) có khóa chính tổng hợp (`driver_id`: Partition Key; `timestamp`: Sort Key), chế độ On-Demand. |
| **CloudWatch và Budgets (Dịch vụ AWS 6)** | Thu thập log chạy Lambda, theo dõi độ trễ/lỗi API, kích hoạt CloudWatch Alarms và theo dõi chi phí tháng qua AWS Budgets. |

### 4.3. Các bước xử lý chính (theo sơ đồ kiến trúc)

1. **Bước (1)–(3) [Luồng A – Thu hình và suy luận AI cục bộ]:** Webcam thu hình 30 FPS **(1)** trong trình duyệt, gửi các khung JPEG **(2)** tới FastAPI tại `127.0.0.1:8000`. Server chạy **MediaPipe Face Landmarker** và **MobileNetV3-Small** **(3)** để tính `EAR`, `MAR` và tư thế đầu 3D (`Pitch`, `Yaw`, `Roll`).
2. **Bước (4)–(6) [Luồng A – Bộ quy tắc thời gian và cảnh báo giọng nói]:** `DriverStateEngine` kiểm tra ngưỡng thời gian **(4)**. Nếu xác nhận nguy cơ, hệ thống trả trạng thái cảnh báo **(5)** và phát **giọng nói tiếng Việt (`< 30 ms` theo mục tiêu)** qua loa **(6)**, đồng thời ghi đặc trưng CSV **(6a)** và lưu vào bộ đệm retry ngoại tuyến `data/driver_events.json` **(6b)**.
3. **Bước (7)–(10) [Luồng B – Đồng bộ sự kiện bất đồng bộ lên cloud]:** Bộ tạo metadata gửi JSON sự kiện (`~220–300 byte`) qua `HTTPS POST /events` **(7)** tới **API Gateway (`o0ffwvi2v5`)**. API gọi **Lambda `DriverEventWriter`** **(8)** để kiểm tra và lưu bản ghi vào bảng **DynamoDB `DriverMonitoringEvents`** **(9)–(10)**.
4. **Bước (11)–(13) [Luồng C – Phân phối web HTTPS và xác thực]:** Người dùng truy cập `https://di8pw2yp8likv.cloudfront.net` **(11)**. **CloudFront** đọc SPA React tĩnh từ **S3 (`fcaj-driver-monitoring-phuong2026`)** qua OAC **(12)**. Luồng đăng nhập được mô tả trong tài liệu nguồn có sử dụng thông tin đăng nhập băm `SHA-256` và khôi phục mật khẩu bằng Gmail SMTP OTP **(13)**.
5. **Bước (14)–(17) [Luồng D – Truy vấn, phân tích và quản trị]:** Các trang dashboard, lịch sử sự kiện và phân tích gửi `HTTPS GET /events` **(14)** qua **API Gateway**, gọi **Lambda `DriverEventReader`** **(15)** để truy vấn **DynamoDB** **(16)** và hiển thị biểu đồ **(17)**. **CloudWatch, IAM, CloudTrail và Budgets** hỗ trợ theo dõi bảo mật, nhật ký và chi phí.

### 4.4. Sơ đồ kiến trúc tổng thể

<div style="text-align: center; margin: 20px 0;">
  <img src="/fcj-workshop-template/images/33.png" alt="Kiến trúc Edge-Cloud kết hợp của hệ thống FCAJ phát hiện tài xế buồn ngủ và mất tập trung" style="width: 95%; max-width: 1200px; border-radius: 8px;">
  <p><em>Hình 1. Kiến trúc Edge-Cloud mục tiêu của hệ thống FCAJ Driver Drowsiness & Distraction Detection.</em></p>
</div>

### 4.5. Bảo mật, giám sát và kiểm soát chi phí

- **HTTPS và CORS:** Phân phối frontend qua **CloudFront HTTPS**; giới hạn CORS của **API Gateway** theo các phương thức (`GET`, `POST`, `OPTIONS`) và header được phép.
- **Privacy-by-Design (`AWS-18`):** Xử lý ảnh camera trong RAM của Edge; không tải ảnh hoặc video thô lên S3/DynamoDB.
- **IAM quyền tối thiểu và bảo vệ bí mật:** Gắn IAM Execution Role giới hạn phạm vi vào `DriverEventWriter`/`DriverEventReader`; băm mật khẩu bằng `SHA-256`, loại tệp `.env` chứa thông tin SMTP khỏi Git bằng `.gitignore`.
- **Giám sát CloudWatch:** Chuyển log của Lambda vào `/aws/lambda/DriverEventWriter` và `/aws/lambda/DriverEventReader`; cấu hình cảnh báo với `Lambda Errors >= 1` và `API Gateway 5XX > 0`.
- **Kiểm soát chi phí:** Sử dụng định giá theo mức dùng cho các dịch vụ cloud và cấu hình **AWS Budgets** cảnh báo ở mức `5 USD/tháng`.

---

## 5. Kế hoạch triển khai dự án (10 tuần)

| Thời gian | Trọng tâm | Công việc chính | Sản phẩm bàn giao |
| :--- | :--- | :--- | :--- |
| **Tuần 1** | **Chiến lược cloud và khảo sát bài toán** | Khảo sát vấn đề buồn ngủ/mất tập trung; nghiên cứu hạ tầng AWS toàn cầu, IAM và tính khả thi của Edge–Cloud. | Xác định phạm vi dự án và hướng nghiên cứu cloud. |
| **Tuần 2** | **Yêu cầu và thiết kế kiến trúc** | Xác định ranh giới Luồng 1 (Edge AI) và Luồng 2 (AWS Serverless); thiết kế sơ đồ 17 bước và lược đồ DynamoDB. | Đặc tả yêu cầu và sơ đồ kiến trúc Edge–Cloud hoàn chỉnh. |
| **Tuần 3** | **Mô hình AI và đặc trưng không gian** | Khởi tạo GitHub `fcaj-driver-monitoring`; tích hợp MediaPipe (478 landmarks), MobileNetV3-Small; tính EAR, MAR, tư thế đầu 3D. | Model checkpoint (`models/`) và module đặc trưng (`src/`). |
| **Tuần 4** | **Driver State Engine và FastAPI** | Xây dựng luật theo thời gian (nhắm mắt 1,4 s, ngáp 0,70 s, quay đầu 3,0 s), bù Pitch khi ngáp, API `/api/v1/inference/frame`. | Server FastAPI cục bộ cổng `8000`, có Swagger UI. |
| **Tuần 5** | **Frontend React và Edge Monitor** | Xây dựng React 19 + Vite, overlay webcam trực tiếp, chỉ số EAR/MAR/Pitch/Yaw/Roll và hiệu chuẩn Head Pose một chạm. | Giao diện Edge Monitor kết nối FastAPI. |
| **Tuần 6** | **Cảnh báo tiếng Việt và bộ đệm ngoại tuyến** | Tạo âm thanh `.mp3`, nhúng dữ liệu âm thanh Base64, tích hợp Edge Watchdog và hàng đợi retry `data/driver_events.json` (`ERR-08`). | Cảnh báo giọng nói mục tiêu `< 30 ms` và cơ chế lưu đệm khi mất mạng. |
| **Tuần 7** | **DynamoDB, Lambda và IAM** | Tạo `DriverMonitoringEvents` tại `ap-southeast-1`; triển khai `DriverEventWriter`, `DriverEventReader` (Python 3.12), phân quyền IAM tối thiểu. | Lớp cơ sở dữ liệu và tính toán serverless hoạt động trên AWS. |
| **Tuần 8** | **API Gateway, xác thực và đồng bộ Gmail OTP** | Tạo HTTP API `fcaj-driver-monitoring-api`, các route `POST/GET /events`, CORS; triển khai đăng nhập SHA-256 và OTP 6 chữ số qua Gmail SMTP. | Đồng bộ hai chiều sự kiện và tài khoản giữa Edge và AWS. |
| **Tuần 9** | **S3, CloudFront HTTPS và Analytics** | Build với `npm run build`, tải lên S3, cấu hình CloudFront HTTPS và hoàn thiện Dashboard/Event History/Analytics. | Website HTTPS tại `https://di8pw2yp8likv.cloudfront.net`. |
| **Tuần 10** | **CloudWatch, kiểm thử và demo** | Cấu hình log/cảnh báo CloudWatch, kiểm tra chi phí Calculator (`2,60 USD/tháng`), kiểm thử end-to-end và hoàn thiện tài liệu Hugo song ngữ. | Nền tảng demo FCAJ và báo cáo thực tập hoàn chỉnh. |

---

## 6. Dự toán ngân sách

Vì toàn bộ suy luận thị giác máy tính 30 FPS được xử lý trên Edge (**Luồng 1**) và **Luồng 2** dùng kiến trúc **serverless trả phí theo mức sử dụng** tại **Singapore (`ap-southeast-1`)** (không dùng EC2 GPU, RDS hay NAT Gateway), chi phí cloud được dự kiến ở mức thấp.

### 6.1. Các giả định của dự toán

| Thông số | Giả định |
| :--- | :--- |
| **Khu vực AWS** | `ap-southeast-1` (Asia Pacific – Singapore) |
| **Website tĩnh (Amazon S3)** | `5 GB` Standard storage, `1.000 PUT`, `10.000 GET` mỗi tháng |
| **CDN (Amazon CloudFront)** | `10 GB` dữ liệu truyền ra Internet, `50.000` yêu cầu HTTPS/tháng |
| **Lưu lượng API (API Gateway)** | HTTP API (`o0ffwvi2v5`), `300.000` yêu cầu/tháng (`POST/GET /events`) |
| **Tính toán serverless (Lambda)** | `100.000` lượt gọi/tháng, `128 MB` RAM, thời lượng trung bình `30–100 ms` |
| **Cơ sở dữ liệu (DynamoDB)** | On-Demand: `5 GB` lưu trữ, `100.000` đơn vị ghi và `300.000` đơn vị đọc/tháng |
| **Giám sát (CloudWatch)** | `1 GB` log, `5` custom metrics và `2` operational alarms |

### 6.2. Dự toán chi phí hằng tháng và hằng năm (AWS Pricing Calculator)

| # | Dịch vụ | Cơ sở tính toán (`ap-southeast-1`) | Chi phí/tháng (USD) |
| :-: | :--- | :--- | ---: |
| **1** | **Amazon S3** | `5 GB` Standard + `1.000 PUT` + `10.000 GET` cho bản React `dist/` | **0,0525 USD** |
| **2** | **Amazon CloudFront** | `10 GB` truyền dữ liệu HTTPS CDN + `50.000` yêu cầu HTTPS (`E1KN2MX5SSCDN2`) | **0,0500 USD** |
| **3** | **Amazon API Gateway (HTTP API)** | `300.000` lượt gọi `/events` (ước tính rẻ hơn REST API cũ khoảng `70%`) | **0,3100 USD** |
| **4** | **AWS Lambda** | `100.000` lượt gọi, RAM `128 MB` (`DriverEventWriter` và `DriverEventReader`) | **0,0300 USD** |
| **5** | **Amazon DynamoDB (On-Demand)** | `5 GB` lưu trữ + `100.000` lượt ghi + `300.000` lượt đọc trên `DriverMonitoringEvents` | **1,1500 USD** |
| **6** | **Amazon CloudWatch** | `1 GB` log (`/aws/lambda/DriverEvent*`) cùng custom metrics và alarms | **1,0115 USD** |
| | **TỔNG CHI PHÍ DỰ KIẾN** | **Khoảng `2,60 USD/tháng` (`31,20 USD/12 tháng`, trả trước `0 USD`; tài liệu nguồn cho rằng có thể là `0 USD` nếu thuộc Free Tier)** | **~2,60 USD/tháng** |

### 6.3. Biện pháp kiểm soát chi phí

- Thiết lập **AWS Budgets** gửi email khi đạt `50%`, `80%` và `100%` của ngưỡng `5 USD/tháng`.
- Xử lý 100% khung hình tại Edge, chỉ gửi metadata JSON (`~220–300 byte`) khi thực sự phát hiện vi phạm.
- Dùng **API Gateway HTTP API** thay cho REST API để giảm chi phí gọi API (tài liệu nguồn nêu mức tối đa khoảng 70%).
- Sử dụng **DynamoDB On-Demand** và **Lambda RAM 128 MB** để giảm chi phí khi hệ thống nhàn rỗi (tài liệu nguồn đặt mục tiêu `0 USD` khi không có hoạt động).
- Đặt thời gian lưu log CloudWatch `14–30 ngày` và tuân thủ danh sách thu hồi tài nguyên khi ngừng môi trường thử nghiệm (tài liệu nguồn dẫn đến mục `5.6`).

### 6.4. Tài liệu tham khảo về giá

- [AWS Pricing Calculator](https://calculator.aws/)
- [Bảng giá Amazon S3](https://aws.amazon.com/s3/pricing/)
- [Bảng giá Amazon CloudFront](https://aws.amazon.com/cloudfront/pricing/)
- [Bảng giá Amazon API Gateway](https://aws.amazon.com/api-gateway/pricing/)
- [Bảng giá AWS Lambda](https://aws.amazon.com/lambda/pricing/)
- [Bảng giá Amazon DynamoDB](https://aws.amazon.com/dynamodb/pricing/)
- [Bảng giá Amazon CloudWatch](https://aws.amazon.com/cloudwatch/pricing/)

---

## 7. Đánh giá rủi ro và phương án giảm thiểu

| # | Rủi ro | Tác động | Khả năng | Mức nghiêm trọng | Giải pháp và phương án dự phòng |
| :-: | :--- | :-: | :-: | :-: | :--- |
| **1** | **Mất Internet khi lái xe (`ERR-08`)** | Cao | Cao | Cao | Chạy AI và cảnh báo giọng nói hoàn toàn tại Edge; lưu sự kiện trong `data/driver_events.json` (`synced_to_aws: false`) và tự gửi lại khi có mạng. |
| **2** | **Cảnh báo mất tập trung sai khi ngáp/chớp mắt** | Trung bình | Trung bình | Trung bình | Dùng cửa sổ thời gian (nhắm mắt `1,4 s`, quay đầu `3,0 s`), bù Pitch khi hàm hạ (`MAR >= 0.42`) và hiệu chuẩn Head Pose một chạm. |
| **3** | **Rủi ro riêng tư khuôn mặt và lộ video** | Nghiêm trọng | Thấp | Cao | Áp dụng Privacy-by-Design: xử lý ảnh trong RAM của Edge và chỉ gửi metadata JSON (`~220–300 byte`) qua HTTPS. |
| **4** | **Trình duyệt chặn webcam hoặc âm thanh trên URL cloud** | Cao | Trung bình | Cao | Phân phối frontend bằng **CloudFront HTTPS (`TLS 1.2/1.3`)** để đáp ứng quy tắc WebRTC; nhúng cảnh báo tiếng Việt dưới dạng Base64 data URL. |
| **5** | **Lỗi CORS hoặc chuyển đổi kiểu dữ liệu** | Trung bình | Trung bình | Trung bình | Cấu hình CORS rõ ràng (`GET, POST, OPTIONS`) trên API Gateway; chuyển số thực Python thành `Decimal` trong `DriverEventWriter` và `DriverEventReader`. |
| **6** | **Webcam ngắt kết nối hoặc AI server lỗi (`ERR-01/04`)** | Cao | Thấp | Trung bình | Tích hợp Edge Watchdog theo dõi camera/backend để phát hiện lỗi và phát cảnh báo âm thanh riêng cho sự cố phần cứng. |
| **7** | **Phạm vi dự án mở rộng vượt timeline 10 tuần** | Cao | Trung bình | Cao | Ưu tiên hai luồng chính (Edge AI và các dịch vụ AWS cốt lõi), chốt phạm vi demo sớm và chuyển tích hợp phần cứng xe không thiết yếu sang giai đoạn sau. |

---

## 8. Kết luận và kết quả mong đợi

**FCAJ – Driver Drowsiness & Distraction Detection System** minh họa cách **AI tại Edge** và **hạ tầng AWS Serverless Cloud** bổ trợ cho nhau trong bài toán an toàn giao thông. Nhờ xử lý thị giác máy tính (`MediaPipe Face Landmarker` và `MobileNetV3-Small`) cùng cảnh báo tiếng Việt tại Edge (mục tiêu `< 30 ms`) và sử dụng **DynamoDB, Lambda, IAM, API Gateway, S3, CloudFront, CloudWatch** để phân phối dashboard và lưu lịch sử sự kiện, hệ thống hướng tới phản hồi nhanh, hoạt động khi mất mạng, bảo vệ quyền riêng tư và chi phí cloud thấp (`~2,60 USD/tháng`).

Khi hoàn thành dự án 10 tuần, nhóm dự kiến bàn giao phiên bản triển khai thể hiện giám sát tài xế theo thời gian thực, cảnh báo tiếng Việt, lưu đệm khi mất kết nối và phân tích tập trung trên AWS.

| Nhóm sản phẩm bàn giao | Kết quả mong đợi |
| :--- | :--- |
| **Sản phẩm** | Ứng dụng web và Edge tích hợp giám sát chỉ số khuôn mặt 30 FPS, cảnh báo tiếng Việt, bộ đệm ngoại tuyến và phân tích cloud tập trung. |
| **Kỹ thuật** | Tích hợp `FastAPI + MediaPipe + PyTorch MobileNetV3` với hạ tầng serverless AWS (DynamoDB, Lambda, IAM, API Gateway, S3, CloudFront, CloudWatch). |
| **Vận hành** | Edge Watchdog, nhóm log và alarms CloudWatch, khôi phục mật khẩu qua Gmail SMTP OTP và vận hành serverless tối ưu chi phí khoảng `2,60 USD/tháng`. |
| **Khả năng mở rộng** | Kiến trúc serverless cloud không lưu trạng thái, hướng tới mở rộng từ thử nghiệm một tài xế đến hàng nghìn phương tiện trong đội xe mà không cần tự cấp phát máy chủ. |
