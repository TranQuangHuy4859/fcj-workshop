---
title: "Amazon S3 & CloudFront - Lưu trữ Website và phân phối HTTPS"
date: 2026-11-29
weight: 4
chapter: false
pre: "<b> 5.4.4. </b>"
---
Đây là thành phần cuối cùng của **Luồng 2 (AWS Serverless Cloud)**, chịu trách nhiệm triển khai giao diện giám sát **React 19 + Vite** lên môi trường Cloud.

Trong bước này, hệ thống kết hợp hai dịch vụ AWS:

- **Dịch vụ AWS 5 – Amazon S3:** Lưu trữ các file tĩnh đã được biên dịch từ thư mục production `dist/`.
- **Dịch vụ AWS 6 – Amazon CloudFront:** Phân phối ứng dụng đến người dùng thông qua mạng CDN toàn cầu và cung cấp kết nối HTTPS.

Việc kết hợp Amazon S3 và Amazon CloudFront giúp triển khai giao diện FCAJ mà không cần duy trì máy chủ Web riêng, đồng thời hỗ trợ truy cập an toàn từ trình duyệt.

> **Tại sao HTTPS thông qua CloudFront là cần thiết?**
>
> Các trình duyệt hiện đại như Google Chrome và Microsoft Edge chỉ cho phép sử dụng webcam thông qua `navigator.mediaDevices.getUserMedia()` trong secure context, chẳng hạn như HTTPS hoặc `localhost`. Do đó, việc phân phối ứng dụng thông qua Amazon CloudFront với HTTPS giúp trình duyệt có thể cấp quyền truy cập camera phục vụ giám sát tài xế theo thời gian thực. Giao thức HTTPS cũng hỗ trợ bảo vệ dữ liệu trong quá trình truyền tải và cho phép ứng dụng sử dụng các tính năng Web yêu cầu secure context.

---

## 1. Build Frontend Production Bundle (`React 19 + Vite`)

Trước khi tải ứng dụng lên Amazon S3, cần kiểm tra cấu hình môi trường production để đảm bảo giao diện React kết nối đúng với Amazon API Gateway đã triển khai ở mục `5.4.3`.

Mở file `.env.production` bên trong thư mục `fcaj-driver-monitoring` và cấu hình:

```env
VITE_AWS_API_BASE_URL=https://o0ffwvi2v5.execute-api.ap-southeast-1.amazonaws.com
VITE_LOCAL_API_BASE_URL=http://127.0.0.1:8000
```

Trong đó:

- `VITE_AWS_API_BASE_URL`: Địa chỉ API Gateway được sử dụng khi ứng dụng chạy trên môi trường Cloud.
- `VITE_LOCAL_API_BASE_URL`: Địa chỉ Backend Local được sử dụng trong môi trường phát triển.

### Các bước Build ứng dụng

**Bước 1: Mở Terminal**

Mở Terminal tại thư mục dự án `fcaj-driver-monitoring`.

**Bước 2: Chạy lệnh Build**

```bash
cd "C:\Users\MINH PHUONG\fcaj-driver-monitoring"
npm run build
```

**Bước 3: Kiểm tra thư mục `dist/`**

Sau khi lệnh `npm run build` hoàn tất, Vite tạo thư mục `dist/` chứa các tài nguyên production đã được tối ưu hóa.

Cấu trúc thư mục bao gồm:

| Thành phần | Chức năng |
|---|---|
| `index.html` | File HTML chính, đóng vai trò điểm khởi chạy của Single Page Application (SPA) |
| `assets/` | Chứa các file JavaScript và CSS đã được minify, tối ưu cho môi trường production |
| `audio/` | Chứa các file âm thanh cảnh báo tiếng Việt định dạng MP3 |

Các file âm thanh được sử dụng trong FCAJ bao gồm:

- `alert_drowsy_vi.mp3`
- `alert_distracted_vi.mp3`
- `alert_hardware_vi.mp3`
- `alert_test_vi.mp3`

Một số tài nguyên âm thanh có thể được nhúng dưới dạng **Base64 Data URL** trong bundle JavaScript nhằm hạn chế các request tải file âm thanh riêng biệt. Các file MP3 trong thư mục `audio/` vẫn cần được giữ lại nếu ứng dụng tham chiếu trực tiếp đến chúng.

Sau khi kiểm tra các tài nguyên trong `dist/`, có thể tiến hành tải toàn bộ nội dung lên Amazon S3.

---

## 2. Dịch vụ AWS 5: Amazon S3 – Lưu trữ Static Web Assets

Amazon S3 được sử dụng làm tầng lưu trữ các file tĩnh của ứng dụng FCAJ. Bucket được tạo với tên:

`fcaj-driver-monitoring-phuong2026`

Các file production như `index.html`, JavaScript, CSS và tài nguyên âm thanh sẽ được lưu trữ trong bucket này để CloudFront truy xuất và phân phối đến người dùng.

### Các bước tạo S3 Bucket

**Bước 1: Truy cập Amazon S3**

- Đăng nhập vào **AWS Management Console**.
- Chọn Region `Asia Pacific (Singapore) – ap-southeast-1`.
- Tìm kiếm và mở **Amazon S3**.
- Nhấn **Create bucket**.

**Bước 2: Cấu hình Bucket**

Thiết lập các thông số sau:

| Configuration | Value |
|---|---|
| Bucket name | `fcaj-driver-monitoring-phuong2026` |
| AWS Region | `Asia Pacific (Singapore) ap-southeast-1` |
| Object Ownership | `ACLs disabled (recommended)` |
| Default encryption | `Server-side encryption with Amazon S3 managed keys (SSE-S3)` |

Đối với bucket sử dụng CloudFront Origin Access Control (OAC), nên giữ **Block Public Access** được bật để ngăn truy cập công khai trực tiếp vào các object trong S3.

**Bước 3: Upload Production Files**

Sau khi tạo bucket:

1. Mở bucket `fcaj-driver-monitoring-phuong2026`.
2. Chọn tab **Objects**.
3. Nhấn **Upload**.
4. Tải toàn bộ nội dung bên trong thư mục `dist/` lên thư mục gốc của bucket.
5. Kiểm tra các object sau khi upload.

Cấu trúc object trong S3 cần có dạng:

```text
fcaj-driver-monitoring-phuong2026/
├── index.html
├── assets/
│   ├── index-xxxxx.js
│   └── index-xxxxx.css
└── audio/
    ├── alert_drowsy_vi.mp3
    ├── alert_distracted_vi.mp3
    ├── alert_hardware_vi.mp3
    └── alert_test_vi.mp3
```

*Lưu ý: Tên file trong thư mục `assets/` có thể thay đổi theo từng lần build do Vite tạo hash cho các tài nguyên.*

### Upload bằng AWS CLI

Ngoài thao tác trên AWS Console, có thể đồng bộ thư mục `dist/` lên S3 bằng AWS CLI:

```bash
aws s3 sync dist/ s3://fcaj-driver-monitoring-phuong2026 --delete --region ap-southeast-1
```

Trong đó:

- `dist/`: Thư mục chứa production bundle.
- `s3://fcaj-driver-monitoring-phuong2026`: Bucket đích.
- `--delete`: Xóa các object cũ trên S3 không còn tồn tại trong thư mục nguồn.
- `--region ap-southeast-1`: Chỉ định AWS Region.

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/12-s3-static-hosting.png" alt="Các production web assets được lưu trữ trong Amazon S3 bucket fcaj-driver-monitoring-phuong2026" style="width: 92%; max-width: 1020px; border-radius: 8px;">
  <p><em>Hình 11. Các tài nguyên production của ứng dụng, bao gồm index.html và thư mục assets, được lưu trữ trong Amazon S3 bucket fcaj-driver-monitoring-phuong2026 tại Region ap-southeast-1.</em></p>
</div>

---

## 3. Dịch vụ AWS 6: Amazon CloudFront – Global HTTPS CDN Distribution (`E1KN2MX5SSCDN2`)

Sau khi tải các tài nguyên production lên Amazon S3, bước tiếp theo là cấu hình **Amazon CloudFront Distribution** để phân phối ứng dụng thông qua HTTPS.

CloudFront hoạt động như một Content Delivery Network (CDN), giúp phân phối nội dung từ các Edge Location gần người dùng hơn, giảm độ trễ truy cập và hỗ trợ tăng tốc độ tải giao diện.

### Các bước tạo CloudFront Distribution

**Bước 1: Tạo Distribution**

- Mở **Amazon CloudFront** trong AWS Management Console.
- Nhấn **Create distribution**.

**Bước 2: Cấu hình Origin**

Tại mục **Origin**, thiết lập:

| Configuration | Value |
|---|---|
| Origin domain | `fcaj-driver-monitoring-phuong2026.s3.ap-southeast-1.amazonaws.com` |
| Origin access | Origin Access Control (OAC) |

Sử dụng **Origin Access Control (OAC)** để CloudFront truy cập các object trong S3 một cách an toàn mà không cần bật quyền truy cập công khai cho bucket.

Sau khi tạo Distribution, cần đảm bảo bucket policy của S3 cho phép đúng CloudFront Distribution truy cập thông qua OAC.

**Bước 3: Cấu hình Default Cache Behavior**

Tại mục **Default cache behavior**, thiết lập:

| Configuration | Value |
|---|---|
| Viewer protocol policy | `Redirect HTTP to HTTPS` |
| Allowed HTTP methods | `GET, HEAD, OPTIONS` |
| Cache policy | `CachingOptimized` |

Với cấu hình này, các request HTTP từ trình duyệt sẽ được chuyển hướng sang HTTPS. CloudFront cũng sử dụng cache để giảm số lần truy xuất trực tiếp đến S3.

**Bước 4: Cấu hình Default Root Object**

Tại mục **Settings**, nhập:

`index.html`

Cấu hình này cho phép CloudFront trả về trang chính khi người dùng truy cập domain mà không chỉ định đường dẫn cụ thể.

**Bước 5: Cấu hình SPA Routing bằng Custom Error Responses**

Do FCAJ sử dụng React Single Page Application (SPA), các đường dẫn phía frontend được xử lý bởi React Router thay vì tồn tại dưới dạng file riêng trên S3.

Khi người dùng tải lại trang bằng phím `F5` tại một đường dẫn nội bộ, CloudFront có thể nhận phản hồi `403 Forbidden` hoặc `404 Not Found` từ S3 nếu object tương ứng không tồn tại.

Để hỗ trợ client-side routing, cấu hình **Custom error responses** trong CloudFront:

| HTTP Error Code | Response Page Path | HTTP Response Code |
|---|---|---|
| `403 (Forbidden)` | `/index.html` | `200 (OK)` |
| `404 (Not Found)` | `/index.html` | `200 (OK)` |

Cấu hình này cho phép CloudFront trả về `index.html` khi nhận lỗi 403 hoặc 404, sau đó React Router xử lý đường dẫn tương ứng trên trình duyệt.

**Bước 6: Hoàn tất Distribution**

Sau khi hoàn tất cấu hình:

- Kiểm tra lại Origin và Cache Behavior.
- Tạo Distribution.
- Chờ Distribution chuyển sang trạng thái `Enabled` và quá trình triển khai hoàn tất.

Thông tin Distribution được sử dụng trong FCAJ:

| Configuration | Value |
|---|---|
| Distribution ID | `E1KN2MX5SSCDN2` |
| Distribution Domain Name | `https://di8pw2yp8likv.cloudfront.net` |
| Origin | `fcaj-driver-monitoring-phuong2026.s3.ap-southeast-1.amazonaws.com` |

Ứng dụng có thể được truy cập tại:

`https://di8pw2yp8likv.cloudfront.net`

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/13-cloudfront-distribution.png" alt="Amazon CloudFront Distribution E1KN2MX5SSCDN2 phân phối ứng dụng FCAJ qua HTTPS" style="width: 92%; max-width: 1020px; border-radius: 8px;">
  <p><em>Hình 12. Amazon CloudFront Distribution E1KN2MX5SSCDN2 ở trạng thái Enabled, phân phối ứng dụng FCAJ thông qua domain HTTPS di8pw2yp8likv.cloudfront.net.</em></p>
</div>

### CloudFront Cache Invalidation

Mỗi khi cập nhật production build và upload phiên bản mới lên S3, CloudFront có thể tiếp tục phân phối các tài nguyên đang được lưu trong cache.

Để yêu cầu CloudFront làm mới nội dung, tạo **Cache Invalidation** cho toàn bộ đường dẫn:

```bash
aws cloudfront create-invalidation \
  --distribution-id E1KN2MX5SSCDN2 \
  --paths "/*"
```

Trong đó:

- `--distribution-id`: ID của CloudFront Distribution.
- `--paths "/*"`: Yêu cầu CloudFront vô hiệu hóa cache cho tất cả đường dẫn.

Sau khi quá trình Invalidation hoàn tất, CloudFront sẽ lấy lại các tài nguyên cần thiết từ S3 theo cấu hình cache.

---

## 4. Kết quả triển khai và vai trò trong kiến trúc FCAJ

Sau khi hoàn thành cấu hình Amazon S3 và Amazon CloudFront, giao diện React Dashboard đã có hạ tầng lưu trữ và phân phối trên AWS Cloud.

**Kết quả triển khai:**

- Build thành công production bundle từ dự án `React 19 + Vite`.
- Tạo S3 bucket `fcaj-driver-monitoring-phuong2026` tại Region `ap-southeast-1`.
- Upload các tài nguyên production từ thư mục `dist/` lên S3.
- Cấu hình CloudFront Distribution với ID `E1KN2MX5SSCDN2`.
- Sử dụng Origin Access Control (OAC) để bảo vệ quyền truy cập S3 thông qua CloudFront.
- Bật chuyển hướng HTTP sang HTTPS.
- Cấu hình `index.html` làm Default Root Object.
- Thiết lập Custom Error Responses để hỗ trợ React SPA routing.
- Sử dụng Cache Invalidation để làm mới nội dung sau khi triển khai phiên bản mới.

**Vai trò của hai dịch vụ trong FCAJ:**

| Thành phần | Vai trò |
|---|---|
| Amazon S3 | Lưu trữ HTML, JavaScript, CSS và các tài nguyên tĩnh của React Dashboard |
| Amazon CloudFront | Phân phối nội dung qua CDN và cung cấp HTTPS |
| Origin Access Control | Kiểm soát quyền truy cập từ CloudFront đến S3 |
| CloudFront Cache | Lưu trữ tạm thời tài nguyên tại Edge Locations để tăng tốc độ tải |
| Cache Invalidation | Làm mới nội dung được lưu trong CloudFront sau mỗi lần cập nhật |

**Luồng triển khai và truy cập ứng dụng:**

1. Developer chạy `npm run build` để tạo production bundle trong thư mục `dist/`.
2. Các tài nguyên production được upload lên Amazon S3 bucket `fcaj-driver-monitoring-phuong2026`.
3. Amazon CloudFront truy xuất nội dung từ S3 thông qua Origin Access Control.
4. Người dùng truy cập React Dashboard thông qua domain HTTPS của CloudFront.
5. Trình duyệt tải các file HTML, JavaScript, CSS và tài nguyên âm thanh từ CloudFront.
6. Giao diện React gửi request đến Amazon API Gateway để đọc dữ liệu giám sát từ Cloud.
7. CloudFront Cache Invalidation được thực hiện khi cần phân phối phiên bản frontend mới.

**Kết luận:** Việc triển khai Amazon S3 và Amazon CloudFront hoàn thiện tầng lưu trữ và phân phối giao diện Web của FCAJ. S3 đảm nhiệm lưu trữ production assets, trong khi CloudFront cung cấp khả năng phân phối nội dung qua HTTPS, hỗ trợ SPA routing và tăng tốc độ truy cập. Đặc biệt, HTTPS là điều kiện quan trọng để trình duyệt cho phép ứng dụng sử dụng webcam trong quá trình giám sát tài xế theo thời gian thực.
