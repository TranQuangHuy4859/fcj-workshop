---
title: "Bản đề xuất"
date: 2026-11-16
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# Driver Drowsiness & Distraction Detection
## Hệ thống phát hiện tình trạng buồn ngủ và mất tập trung của tài xế kết hợp Edge AI và AWS Serverless

### 1. Tổng quan bài toán / giải pháp

**Driver Drowsiness & Distraction Detection** là hệ thống giám sát và phát hiện sớm tình trạng buồn ngủ hoặc mất tập trung của tài xế trong quá trình lái xe bằng **Computer Vision** kết hợp **AWS Cloud** (triển khai tại Region **`ap-southeast-1` – Singapore**), nhằm nâng cao nhận thức về an toàn giao thông và hạn chế các rủi ro tai nạn có thể xảy ra.

Thay vì đẩy luồng video liên tục lên đám mây để xử lý, hệ thống áp dụng mô hình lai **Hybrid Edge AI + AWS Serverless** với hai luồng xử lý tách biệt:
* **Tại thiết bị biên (Flow 1 – Edge Device / Local):** Hình ảnh khuôn mặt tài xế từ webcam (`640×480`) được xử lý trực tiếp tại chỗ qua **FastAPI Local Backend**, **OpenCV**, **MediaPipe Face Landmarker (478 landmarks)** và **MobileNetV3-Small** để trích xuất các đặc trưng hành vi, phân tích trạng thái theo thời gian và phát cảnh báo giọng nói tiếng Việt tức thời qua loa thiết bị. Video thô hoàn toàn không được truyền ra ngoài thiết bị.
* **Trên nền tảng AWS Cloud (Flow 2 – AWS Serverless):** Chỉ dữ liệu JSON **metadata** của các sự kiện bất thường (`event_id`, `driver_id`, `event_type`, `severity`, `edge_intervention`, `ear`, `mar`, `timestamp`) được gửi lên AWS thông qua **Amazon API Gateway (HTTP API)** và **AWS Lambda** để kiểm tra, chống ghi trùng bằng **Conditional `PutItem`**, lưu trữ trên **Amazon DynamoDB** và hiển thị lịch sử trên giao diện Web Dashboard (**Amazon S3 + CloudFront OAC**) được bảo mật bởi **Amazon Cognito**.

---

### 2. Mục tiêu & phạm vi

**Mục tiêu dự án**
* Xây dựng pipeline thị giác máy tính tại thiết bị biên để trích xuất các chỉ số khuôn mặt gồm **EAR** (*Eye Aspect Ratio*), **MAR** (*Mouth Aspect Ratio*), phân loại trạng thái vùng mắt bằng **MobileNetV3-Small** (`Open`, `Half-Open`, `Closed`), ước lượng tư thế đầu **Head Pose** (`Pitch`, `Yaw`, `Roll` hiệu chuẩn 25 khung hình) và thử nghiệm **Gaze Direction** (hướng nhìn).
* Áp dụng bộ phân tích chuỗi thời gian (**`DriverStateEngine`**) dựa trên cửa sổ trượt và tập luật *rule-based* để nhận diện chính xác 5 trạng thái của tài xế, hạn chế cảnh báo giả và phát cảnh báo âm thanh tiếng Việt 3 cấp độ tại chỗ.
* Triển khai hạ tầng backend **AWS Serverless** gọn nhẹ, bảo mật và tối ưu chi phí (`$2.60/tháng`) để tiếp nhận, lưu trữ chống trùng lặp và truy vấn lịch sử sự kiện.
* Đảm bảo hệ thống hoạt động ổn định ngay cả khi mất kết nối Internet thông qua cơ chế ghi log CSV đặc trưng, lưu đệm sự kiện cục bộ (**Local Event Buffer**) và tự động gửi lại (**Background Retry Worker** chu kỳ 5 giây).

**Phạm vi thực hiện**
* **Xử lý AI tại Edge:** Thu thập khung hình qua webcam (`640×480`), nhận diện 478 điểm mốc khuôn mặt (*facial landmarks*), trích xuất 34 chỉ số đặc trưng và phân tích trạng thái theo thời gian. Thành phần phân tích hướng nhìn (**Gaze Direction**, sử dụng các điểm mốc mống mắt `468–477`) được triển khai ở nhánh nghiên cứu ở mức thử nghiệm và cần đánh giá thêm trước khi đưa vào làm tiêu chí nhận diện chính thức.
* **Hạ tầng AWS Cloud:** Xây dựng hoàn chỉnh các dịch vụ Serverless tại Region **`ap-southeast-1` (Singapore)** gồm **Amazon API Gateway (HTTP API)**, **AWS Lambda** (`DriverEventWriter` & `DriverEventReader`), **Amazon DynamoDB** (`DriverMonitoringEvents`), **Amazon Cognito**, **Amazon S3 (private)**, **Amazon CloudFront (OAC)**, **Amazon CloudWatch**, **AWS IAM**, **AWS CloudTrail** và **AWS Budgets** (cùng **AWS WAF** ở mức thành phần bảo vệ mở rộng *Optional*).
* **Kiểm thử & Đánh giá:** Đánh giá độ chính xác nhận diện trong nhiều điều kiện ánh sáng, góc quay camera khác nhau và kiểm thử khả năng đồng bộ dữ liệu khi ngắt/khôi phục kết nối mạng.

---

### 3. Vấn đề cần giải quyết

* **Khó nhận biết kịp thời dấu hiệu buồn ngủ và mất tập trung:** Các biểu hiện như nhắm mắt kéo dài, ngáp liên tục, thay đổi tư thế đầu hoặc lệch hướng nhìn diễn ra nhanh, khiến tài xế khó tự kiểm soát nếu không có công cụ hỗ trợ theo dõi liên tục.
* **Hạn chế của kiến trúc xử lý video tập trung trên Cloud:** Việc truyền luồng video thời gian thực lên đám mây đòi hỏi băng thông mạng lớn, làm tăng độ trễ phản hồi trong các tình huống cần cảnh báo tức thì, phát sinh chi phí hạ tầng cao và tiềm ẩn rủi ro xâm phạm quyền riêng tư hình ảnh của tài xế.
* **Thất thoát hoặc trùng lặp dữ liệu khi mạng không ổn định:** Thiết bị hoạt động trên phương tiện di chuyển dễ gặp tình trạng rớt mạng tạm thời. Nếu thiếu cơ chế lưu trữ tạm tại chỗ và kiểm soát định danh sự kiện duy nhất, dữ liệu cảnh báo có thể bị mất hoặc bị ghi lặp nhiều lần khi hệ thống gửi lại.

---

### 4. Kiến trúc giải pháp sơ bộ

![Driver Drowsiness & Distraction Detection Architecture](/fcj-workshop-template/images/33.png)

#### Luồng xử lý 10 giai đoạn của hệ thống

1. **Thu thập dữ liệu tại Edge:** Webcam thu thập hình ảnh khuôn mặt tài xế theo thời gian thực qua trình duyệt (`WebRTC getUserMedia`, độ phân giải `640×480`) và gửi khung hình JPEG cục bộ (~5 FPS) tới **FastAPI Local Backend** (kèm chế độ dự phòng chạy mô hình WebAssembly trực tiếp trên trình duyệt). Video thô không được gửi lên AWS.
2. **Xử lý AI tại Edge:** Sử dụng **OpenCV** kết hợp **MediaPipe Face Landmarker (478 landmarks)**, **MobileNetV3-Small** (phân loại ảnh vùng mắt `Open`, `Half-Open`, `Closed`) và **Head Pose Estimation** (hiệu chuẩn tư thế trung tính 25 khung hình) để trích xuất các chỉ số **EAR**, **MAR**, góc xoay đầu (`Pitch`, `Yaw`, `Roll`) và thử nghiệm **Gaze Direction**.
3. **Phân tích trạng thái theo thời gian (`DriverStateEngine`):** Các đặc trưng không gian được đưa qua bộ phân tích chuỗi thời gian theo cửa sổ trượt (*sliding-window*) và tập luật *rule-based* để phân loại 5 trạng thái (`NORMAL`, `DROWSY_CANDIDATE`, `DISTRACTION_CANDIDATE`, `YAWNING_CANDIDATE`, `UNKNOWN`) với các ngưỡng thời gian duy trì và ngưỡng trễ (*hysteresis*).
4. **Cảnh báo tức thời & Lưu trữ cục bộ tại thiết bị:** Hệ thống thực hiện đồng thời 3 nhánh: phát âm thanh cảnh báo giọng nói tiếng Việt 3 cấp độ qua loa thiết bị; ghi log CSV 34 chỉ số phục vụ nghiên cứu; và lưu metadata sự kiện kèm mã `event_id` duy nhất vào **Local Event Buffer** (`data/driver_events.json`), tự động gửi lại mỗi 5 giây qua **Background Retry Worker** khi mạng gián đoạn.
5. **Gửi dữ liệu lên AWS:** Thiết bị gửi bản tin JSON metadata qua giao thức **HTTPS `POST /events`** tới **Amazon API Gateway (HTTP API)** tại Region `ap-southeast-1`.
6. **Kiểm tra và ghi nhận sự kiện:** Request từ API Gateway được chuyển tới hàm **AWS Lambda (`DriverEventWriter`)** để kiểm tra tính hợp lệ (*validate*). Sau đó, Lambda thực hiện lệnh **Conditional `PutItem`** vào bảng **Amazon DynamoDB (`DriverMonitoringEvents`)** dựa trên khóa `event_id` nhằm ngăn chặn việc ghi trùng sự kiện khi thiết bị thực hiện `retry`.
7. **Đăng nhập và xác thực:** Dashboard sử dụng **Amazon Cognito User Pool** để quản lý đăng ký, đăng nhập và cấp phát **JWT**. **API Gateway** tích hợp **JWT Authorizer** để xác thực quyền truy cập của từng request.
8. **Truy vấn lịch sử:** Khi người dùng xem lịch sử sự kiện trên Dashboard, ứng dụng gửi **`GET /events`** qua API Gateway tới hàm **AWS Lambda (`DriverEventReader`)** để truy vấn dữ liệu từ DynamoDB theo `driver_id`.
9. **Hiển thị Dashboard:** Giao diện Frontend (**React + Vite**) được đóng gói tĩnh, lưu trữ trên **Amazon S3 (private)** và phân phối thông qua **Amazon CloudFront** sử dụng **Origin Access Control (OAC)**.
10. **Giám sát hệ thống và Quản trị:** **Amazon CloudWatch** thu thập API access logs, Lambda logs, errors, duration và DynamoDB metrics để cảnh báo bất thường; **AWS IAM** phân quyền truy cập theo đặc quyền tối thiểu; **AWS CloudTrail** ghi nhận lịch sử hoạt động tài khoản và **AWS Budgets** kiểm soát ngân sách vận hành.

#### Tổng hợp các dịch vụ AWS sử dụng

| Nhóm chức năng | Dịch vụ AWS | Vai trò trong kiến trúc |
| --- | --- | --- |
| **Tiếp nhận & Xử lý API** | Amazon API Gateway (HTTP API), AWS Lambda | Tiếp nhận `POST/GET /events` từ Edge Device và Dashboard, xác thực JWT và thực thi logic ghi/đọc dữ liệu (`DriverEventWriter` & `DriverEventReader`). |
| **Lưu trữ dữ liệu** | Amazon DynamoDB | Lưu trữ metadata sự kiện tập trung tại bảng `DriverMonitoringEvents`, đảm bảo tính duy nhất bằng Conditional `PutItem` theo `event_id`. |
| **Frontend & Phân phối** | Amazon S3 (private), Amazon CloudFront (OAC) | Lưu trữ mã nguồn web tĩnh React + Vite an toàn và phân phối giao diện Dashboard tới người dùng qua HTTPS. |
| **Xác thực & Bảo mật** | Amazon Cognito, AWS IAM, AWS WAF *(Optional)* | Quản lý tài khoản người dùng/JWT, phân quyền truy cập dịch vụ theo đặc quyền tối thiểu và bảo vệ lớp biên API. |
| **Giám sát & Chi phí** | Amazon CloudWatch, AWS CloudTrail, AWS Budgets | Thu thập logs/metrics/alarms, theo dõi lịch sử gọi API trên tài khoản và cảnh báo ngưỡng chi phí vận hành. |

---

### 5. Kế hoạch & Timeline thực hiện

Lộ trình triển khai dự án được phân bổ bám sát kế hoạch thực tập 11 tuần (từ **21/09/2026** đến **30/11/2026**):

* **Giai đoạn 1 – Nền tảng AWS & Xây dựng Edge Pipeline cơ bản (Tuần 1 – Tuần 8 | 21/09/2026 – 13/11/2026):**
  * Thực hành làm chủ các dịch vụ nền tảng trên AWS (VPC, EC2, S3, DynamoDB, IAM, CloudWatch) và mô hình Serverless.
  * Xây dựng bước đầu pipeline xử lý tại Edge với webcam, OpenCV, MediaPipe Face Landmarker (478 landmarks), MobileNetV3-Small (trích xuất EAR, MAR, Head Pose, Gaze) và bộ phân tích chuỗi thời gian `DriverStateEngine`.
* **Giai đoạn 2 – Thiết kế kiến trúc & Hoàn thiện đề xuất (Tuần 9 | 16/11/2026 – 20/11/2026):**
  * Chốt phạm vi đề tài **Driver Drowsiness & Distraction Detection** theo hướng Hybrid Edge AI + AWS Serverless.
  * Hoàn thiện sơ đồ kiến trúc 10 giai đoạn, thiết kế luồng xác thực/dữ liệu và ước tính chi phí chi tiết trên AWS Pricing Calculator (`$2.60/tháng`).
* **Giai đoạn 3 – Triển khai AWS Cloud, Hoàn thiện Edge & Kiểm thử (Tuần 10 | 23/11/2026 – 27/11/2026):**
  * Triển khai hoàn chỉnh các dịch vụ trên AWS Region `ap-southeast-1`: DynamoDB, Cognito, Lambda (`DriverEventWriter` & `DriverEventReader`), API Gateway, S3 (private), CloudFront (OAC), CloudWatch, IAM, CloudTrail và AWS Budgets.
  * Hoàn thiện cơ chế **Local Event Buffer & Retry (5 giây)**, tinh chỉnh ngưỡng của **`DriverStateEngine`** và đánh giá thêm độ ổn định của nhánh thử nghiệm **Gaze Direction**.
  * Kiểm thử độ chính xác nhận diện trong nhiều điều kiện ánh sáng, góc quay khác nhau và kiểm thử đồng bộ dữ liệu khi ngắt kết nối Internet.
* **Giai đoạn 4 – Tổng hợp báo cáo & Demo bảo vệ dự án (Tuần 11 | 30/11/2026):**
  * Hoàn thiện tài liệu dự án trên trang báo cáo Hugo (GitHub Pages), chạy demo trực tiếp luồng dữ liệu từ Edge lên Cloud và dọn dẹp tài nguyên AWS sau khi hoàn thành.

---

### 6. Bảng dự toán ngân sách & chi phí (Cost Estimation)

Hệ thống ưu tiên sử dụng 100% dịch vụ **AWS Serverless** theo cơ chế tính phí dựa trên mức sử dụng thực tế (*Pay-as-you-go*) tại Region **Asia Pacific (Singapore) (`ap-southeast-1`)**. Theo bảng ước tính từ công cụ **AWS Pricing Calculator**:

* **Chi phí trả trước (Upfront cost):** `$0.00 USD`
* **Chi phí hàng tháng (Monthly cost):** `$2.60 USD`
* **Tổng chi phí 12 tháng đầu (Total 12 months cost):** `$31.20 USD`

| Dịch vụ AWS | Mô tả & Thông số cấu hình ước tính | Upfront (USD) | Monthly (USD) | First 12 Months (USD) |
| --- | --- | :---: | :---: | :---: |
| **Amazon CloudFront** | Phân phối Web Dashboard: Data transfer out to internet `5 GB/tháng`, Data transfer out to origin `0 GB/tháng`, `100,000` HTTPS requests/tháng. | `$0.00` | `$1.1500` | `$13.80` |
| **Amazon CloudWatch** | *Driver Detection - Monitoring and Logging*: Standard Logs ingested `1 GB`, Expected Logs scanned `1 GB`, `3` Standard Resolution Alarm Metrics, `70` mobile OTEL events/spans per visit (sampling rate `1`). | `$0.00` | `$1.0115` | `$12.14` |
| **Amazon DynamoDB** | *Driver Detection - Event Metadata Table*: Chế độ On-demand capacity, Table class `Standard`, kích thước trung bình `1 KB/item`, dung lượng lưu trữ `1 GB`. | `$0.00` | `$0.3100` | `$3.72` |
| **Amazon API Gateway** | *Driver Detection - HTTP API*: Kích thước trung bình `1 KB/request`, ước tính `42` requests/tháng, không dùng Cache. | `$0.00` | `$0.0525` | `$0.63` |
| **AWS Lambda** | *Driver Detection - Event Writer and Reader*: Kiến trúc `x86`, Ephemeral storage `512 MB`, Invoke Mode `Buffered`, `42,000` requests/tháng. | `$0.00` | `$0.0500` | `$0.60` |
| **Amazon S3** | *Driver Detection - React Dashboard Storage*: S3 Standard storage `1 GB/tháng`, `100` PUT/COPY/POST/LIST requests, `10,000` GET/SELECT requests. | `$0.00` | `$0.0300` | `$0.36` |
| **Amazon Cognito** | *Driver Detection - Dashboard Authentication*: `20` người dùng hoạt động hàng tháng (MAU), tắt Advanced security features. | `$0.00` | `$0.0000` | `$0.00` |
| **Tổng cộng (Summary)** | **Tổng hợp chi phí ước tính từ AWS Pricing Calculator** | **`$0.00`** | **`$2.60`** | **`$31.20`** |

Ngoài ra, phần xử lý AI chạy trực tiếp trên thiết bị biên sẵn có của người dùng nên không phát sinh chi phí thuê máy chủ GPU/EC2 trên Cloud; hệ thống tích hợp **AWS Budgets** để giám sát và cảnh báo ngưỡng chi tiêu tự động, đồng thời đánh dấu **AWS WAF** ở mức *Optional* để tối ưu ngân sách giai đoạn thử nghiệm.

---

### 7. Rủi ro & phương án giảm thiểu

| Rủi ro tiềm ẩn | Mức độ ảnh hưởng | Xác suất xảy ra | Phương án giảm thiểu & Khắc phục |
| --- | --- | --- | --- |
| **Mất hoặc chập chờn kết nối Internet trên phương tiện** | Cao | Trung bình | Tách biệt hoàn toàn tác vụ nhận diện AI tại thiết bị biên để cảnh báo giọng nói tiếng Việt tại chỗ không phụ thuộc mạng. Tích hợp **Local Event Buffer** lưu trữ cục bộ sự kiện kèm **Background Retry Worker** (chu kỳ 5 giây) tự động đồng bộ lại lên AWS khi có kết nối. |
| **Ghi trùng dữ liệu sự kiện khi thiết bị thực hiện Retry** | Trung bình | Trung bình | Sinh mã `event_id` duy nhất cho từng sự kiện tại Edge và sử dụng thao tác **Conditional `PutItem`** trên Amazon DynamoDB trong hàm Lambda `DriverEventWriter` để loại bỏ các bản ghi trùng lặp. |
| **Sai lệch nhận diện do ánh sáng yếu hoặc góc quay camera** | Cao | Trung bình | Kết hợp đồng thời nhiều chỉ số (`EAR`, `MAR`, phân loại mắt `MobileNetV3-Small` và `Head Pose` hiệu chuẩn 25 khung hình) qua bộ phân tích chuỗi thời gian **`DriverStateEngine`** với ngưỡng duy trì và ngưỡng trễ (*hysteresis*); tách riêng **Gaze Direction** ở nhánh thử nghiệm để đánh giá kỹ trước khi áp dụng chính thức. |
| **Rủi ro quyền riêng tư hình ảnh và bảo mật truy cập Cloud** | Cao | Thấp | Không truyền video thô lên Cloud (chỉ gửi JSON metadata sự kiện); phân quyền dịch vụ theo nguyên tắc đặc quyền tối thiểu bằng **AWS IAM**, xác thực người dùng qua **Amazon Cognito JWT** và khóa truy cập trực tiếp S3 bằng **Amazon CloudFront OAC**. |
| **Phát sinh chi phí Cloud ngoài dự kiến** | Trung bình | Thấp | Sử dụng kiến trúc Serverless trả phí theo lượt dùng thực tế (`$2.60/tháng` theo ước tính AWS Pricing Calculator), thiết lập ngưỡng cảnh báo tự động qua **AWS Budgets** và kiểm tra định kỳ trên **Amazon CloudWatch**. |
