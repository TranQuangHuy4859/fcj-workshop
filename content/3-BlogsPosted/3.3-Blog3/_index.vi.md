---
title: "Blog 3"
date: 2026-11-24
weight: 3
chapter: false
pre: "<b> 3.3. </b>"
---

# AMAZON EVENTBRIDGE SCHEDULER – DỊCH VỤ NHỎ NHƯNG MẠNH MẼ CHO CÁC DỰ ÁN AWS

Trong quá trình phát triển ứng dụng, nhiều tác vụ không cần được thực hiện ngay lập tức mà phải chạy vào thời điểm xác định hoặc lặp lại theo chu kỳ. Ví dụ: gửi lời nhắc lịch hẹn, cập nhật dữ liệu mỗi 30 phút, xóa bản ghi hết hạn hoặc kiểm tra trạng thái hệ thống vào cuối ngày.

Nếu sử dụng một máy chủ EC2 để xử lý các tác vụ này, chúng ta phải tự duy trì máy chủ, cấu hình môi trường và quản lý cơ chế lập lịch. Điều này có thể gây lãng phí tài nguyên khi mỗi tác vụ chỉ mất vài giây để hoàn thành.

Để giải quyết vấn đề đó, Amazon Web Services cung cấp **Amazon EventBridge Scheduler** – dịch vụ lập lịch không cần máy chủ (serverless), có thể tự động kích hoạt các dịch vụ AWS vào thời điểm đã định mà không cần duy trì máy chủ riêng.

Trong bài viết này, chúng ta sẽ tìm hiểu cách EventBridge Scheduler hoạt động, các kiểu lập lịch, tính năng nổi bật và cách sử dụng dịch vụ này để tự động gọi AWS Lambda trong một dự án thực tế.

### 1. Amazon EventBridge Scheduler là gì?

Amazon EventBridge Scheduler là dịch vụ lập lịch do AWS quản lý, cho phép người dùng tạo và quản lý các tác vụ chạy một lần tại thời điểm cụ thể hoặc lặp lại theo lịch đã xác định.

Thay vì viết chương trình liên tục kiểm tra thời gian rồi gọi API, chúng ta chỉ cần tạo một lịch (Schedule), xác định thời điểm thực thi và lựa chọn dịch vụ đích (Target). EventBridge Scheduler sẽ tự động gửi yêu cầu đến dịch vụ đó khi lịch được kích hoạt.

Một số dịch vụ AWS có thể được kích hoạt thông qua EventBridge Scheduler gồm:

- **AWS Lambda:** Chạy mã để xử lý dữ liệu hoặc thực hiện logic nghiệp vụ.
- **Amazon ECS / AWS Fargate:** Khởi chạy container cho các tác vụ cần nhiều tài nguyên tính toán hơn.
- **AWS Step Functions:** Khởi động quy trình làm việc gồm nhiều bước xử lý.
- **Amazon SNS:** Gửi thông báo đến người đăng ký.
- **Amazon SQS:** Đưa thông điệp vào hàng đợi để xử lý sau.
- **Amazon EventBridge Event Bus:** Phát sự kiện đến các thành phần khác trong hệ thống.

Với tính năng Universal Targets, EventBridge Scheduler có thể gọi hơn 6.000 thao tác API thuộc hơn 270 dịch vụ AWS. Nhờ đó, dịch vụ có thể tích hợp linh hoạt với nhiều thành phần trong kiến trúc Cloud.

<div style="text-align: center; margin: 20px 0;">
  <img src="/fcj-workshop/images/eventbridge-scheduler-architecture.png" alt="Kiến trúc Amazon EventBridge Scheduler" style="width: 90%; max-width: 850px; border-radius: 8px;">
  <p><em>Hình 1 - Minh họa cách Amazon EventBridge Scheduler tạo lịch và kích hoạt các dịch vụ đích trên AWS.</em></p>
</div>

### 2. Các kiểu lập lịch trong EventBridge Scheduler

Một trong những ưu điểm của EventBridge Scheduler là hỗ trợ nhiều kiểu lập lịch, giúp lập trình viên chọn phương án phù hợp với yêu cầu ứng dụng.

**2.1. Lịch chạy một lần (One-time Schedule)**

Lịch chạy một lần chỉ kích hoạt tác vụ một lần tại ngày và giờ đã chỉ định.

Ví dụ:

- Gửi lời nhắc lịch hẹn đến người dùng.
- Tự động gửi thông báo sau 24 giờ kể từ khi người dùng đăng ký.
- Kích hoạt tác vụ vào ngày đơn hàng hết hạn.

Kiểu lập lịch này phù hợp với những tác vụ chỉ cần chạy một lần, không cần lặp lại.

**2.2. Lịch chạy theo khoảng thời gian (Rate-based Schedule)**

Lịch Rate-based thực hiện tác vụ lặp lại sau mỗi khoảng thời gian cố định.

Ví dụ:

```text
rate(30 minutes)
```

Biểu thức trên yêu cầu EventBridge Scheduler gọi dịch vụ đích mỗi 30 phút.

Các trường hợp sử dụng phổ biến:

- Cập nhật dữ liệu ứng dụng theo định kỳ.
- Kiểm tra trạng thái hệ thống.
- Tổng hợp dữ liệu theo chu kỳ.
- Tự động đồng bộ thông tin giữa các dịch vụ.

**2.3. Lịch theo biểu thức Cron (Cron-based Schedule)**

Lịch Cron sử dụng biểu thức Cron để quy định thời điểm thực thi theo phút, giờ, ngày hoặc thứ trong tuần.

Ví dụ:

```text
cron(0 8 ? * MON *)
```

Biểu thức này tương ứng với 8 giờ sáng thứ Hai hằng tuần, theo múi giờ được cấu hình cho lịch.

Một tính năng hữu ích khác là hỗ trợ múi giờ địa phương. Ví dụ:

```text
Asia/Ho_Chi_Minh
```

Nhờ đó, lập trình viên có thể thiết lập lịch theo giờ Việt Nam mà không cần tự chuyển đổi từng thời điểm thực thi sang UTC.

### 3. Những tính năng nổi bật của EventBridge Scheduler

EventBridge Scheduler không chỉ là một bộ hẹn giờ. Dịch vụ còn tích hợp nhiều cơ chế giúp tăng độ tin cậy và giảm công việc vận hành hệ thống.

**3.1. Không cần duy trì máy chủ (Serverless)**

Đây là một trong những lợi ích rõ rệt nhất khi sử dụng EventBridge Scheduler.

Giả sử một ứng dụng cần chạy tác vụ trong vài giây sau mỗi 30 phút. Nếu dùng EC2, máy chủ có thể vẫn phải hoạt động liên tục dù phần lớn thời gian không làm gì.

Với EventBridge Scheduler, AWS quản lý hạ tầng lập lịch bên dưới. Lập trình viên chỉ cần cấu hình Schedule và Target mà không phải vận hành máy chủ chuyên dụng.

Điều này giúp:

- Giảm công việc quản trị máy chủ.
- Không cần viết chương trình liên tục kiểm tra thời gian.
- Hạn chế lãng phí tài nguyên hạ tầng khi không có tác vụ.
- Dễ dàng mở rộng khi số lượng lịch tăng lên.

**3.2. Chính sách thử lại (Retry Policy) – Tự động thử lại khi gọi dịch vụ thất bại**

Trong thực tế, dịch vụ đích có thể tạm thời không khả dụng, bị giới hạn tần suất yêu cầu hoặc không xử lý được một yêu cầu.

EventBridge Scheduler hỗ trợ Retry Policy để tự động thử lại những lần gọi dịch vụ đích không thành công.

Một số giới hạn cấu hình quan trọng:

- Thời gian lưu giữ tối đa đối với sự kiện chưa được xử lý có thể cấu hình đến 24 giờ.
- Số lần thử lại tối đa có thể cấu hình đến 185 lần.
- Các lần thử lại sử dụng cơ chế chờ tăng theo cấp số nhân (exponential backoff).

Nhờ đó, hệ thống có thêm cơ hội hoàn thành tác vụ khi dịch vụ đích gặp sự cố tạm thời.

**3.3. Hàng đợi lưu sự kiện thất bại (Dead-letter Queue – DLQ)**

Nếu Scheduler vẫn không thể chuyển sự kiện đến dịch vụ đích sau số lần thử lại đã cấu hình, lập trình viên có thể sử dụng hàng đợi Amazon SQS làm Dead-letter Queue.

Các sự kiện không được chuyển thành công sẽ được đưa vào DLQ để tiếp tục kiểm tra và xử lý.

Ví dụ, một tác vụ gửi thông báo có thể thất bại vì Lambda Function tạm thời không khả dụng. Thay vì mất dấu sự kiện, hệ thống có thể lưu thông tin sự kiện trong DLQ để nhóm phát triển xác định nguyên nhân và xử lý phù hợp.

**3.4. Khoảng thời gian thực thi linh hoạt (Flexible Time Window)**

Hãy tưởng tượng có hàng nghìn lịch được cấu hình chạy lúc 0 giờ. Nếu tất cả yêu cầu đồng thời gửi đến hệ thống đích, tải xử lý có thể tăng đột biến.

Flexible Time Window cho phép AWS phân bổ các lần gọi dịch vụ trong một khoảng thời gian đã cấu hình.

Ví dụ, nếu chọn cửa sổ thời gian 5 phút, Scheduler có thể gọi dịch vụ đích trong vòng 5 phút kể từ thời điểm đã lập lịch.

Tính năng này phù hợp với tác vụ không yêu cầu thực thi chính xác tại một thời điểm. Nếu cần chạy sát thời gian đã định, có thể tắt Flexible Time Window.

**3.5. Hỗ trợ múi giờ và quản lý tập trung**

EventBridge Scheduler cho phép quản lý lịch thông qua AWS Management Console, AWS CLI và các SDK.

Người dùng cũng có thể chọn múi giờ địa phương khi tạo lịch, chẳng hạn `Asia/Ho_Chi_Minh`.

Với dự án có nhiều tác vụ tự động, có thể dùng Schedule Groups để phân nhóm lịch theo mục đích:

- `development-schedules`
- `production-schedules`
- `notification-schedules`

Cách tổ chức này giúp quản lý và giám sát lịch thuận tiện hơn khi dự án phát triển.

### 4. Ví dụ thực tế: Tự động gọi AWS Lambda mỗi 30 phút

Giả sử dự án có chức năng thu thập dữ liệu định kỳ. Cứ mỗi 30 phút, hệ thống cần gọi một Lambda Function để lấy dữ liệu mới và cập nhật cơ sở dữ liệu.

Có hai cách triển khai:

**4.1. Cách truyền thống: Sử dụng EC2 và Crontab**

Nếu sử dụng EC2, chúng ta cần thực hiện các bước sau:

1. Khởi tạo EC2 instance và cấu hình hệ điều hành.
2. Cài đặt môi trường cần thiết như Python, Node.js hoặc AWS CLI.
3. Viết script để gọi Lambda Function.
4. Cấu hình `crontab` chạy script mỗi 30 phút.
5. Quản lý nhật ký, xử lý lỗi và bảo trì máy chủ.
6. Gắn IAM Role cho EC2 để cấp quyền gọi Lambda.

Cách này có thể hoạt động nhưng đòi hỏi duy trì máy chủ liên tục, ngay cả khi tác vụ thực tế chỉ mất vài giây.

**4.2. Sử dụng EventBridge Scheduler**

Với EventBridge Scheduler, quy trình đơn giản hơn nhiều và có thể cấu hình trực tiếp trên AWS Management Console.

**Bước 1: Tạo lịch (Schedule)**

Mở AWS Management Console, truy cập Amazon EventBridge và chọn Scheduler để tạo lịch mới.

Chọn Recurring schedule, sau đó chọn Rate-based schedule và nhập:

```text
rate(30 minutes)
```

Nếu tác vụ cần chạy theo giờ Việt Nam, chọn `Asia/Ho_Chi_Minh` trong phần cấu hình lịch.

**Bước 2: Chọn dịch vụ đích (Target)**

Chọn AWS Lambda làm dịch vụ đích và chỉ định Lambda Function cần được gọi.

**Bước 3: Cấu hình quyền thực thi (Execution Role)**

Tạo hoặc chọn IAM Execution Role cho phép EventBridge Scheduler gọi Lambda Function.

AWS có thể hỗ trợ tạo Role trong quá trình cấu hình. Tuy nhiên, lập trình viên cần kiểm tra các quyền được cấp và bảo đảm Role chỉ có những quyền thực sự cần thiết.

**Bước 4: Cấu hình xử lý khi xảy ra lỗi**

Tùy yêu cầu dự án, lập trình viên có thể cấu hình:

- Retry Policy để tự động thử lại các lần gọi dịch vụ đích thất bại.
- Amazon SQS DLQ để lưu các sự kiện không thể chuyển thành công.
- Flexible Time Window nếu tác vụ không bắt buộc phải chạy đúng thời điểm đã lập lịch.

Sau khi hoàn tất cấu hình, EventBridge Scheduler sẽ tự động gọi Lambda theo lịch đã định mà không cần máy chủ EC2 riêng.

**4.3. Giám sát quá trình thực thi**

Để kiểm tra hệ thống có hoạt động đúng hay không, lập trình viên có thể sử dụng:

- **Amazon CloudWatch Metrics:** Theo dõi số lần gọi, số lần gọi thất bại và các chỉ số liên quan đến Scheduler.
- **AWS Lambda Monitor:** Kiểm tra số lần gọi, thời gian thực thi và lỗi của Lambda.
- **CloudWatch Logs:** Xem nhật ký do Lambda Function tạo ra và các nhật ký Scheduler đã được cấu hình, nếu có.
- **Amazon SQS DLQ:** Kiểm tra các sự kiện không thể chuyển thành công đến dịch vụ đích.

Việc giám sát thường xuyên giúp phát hiện lỗi sớm và bảo đảm các tác vụ tự động hoạt động như mong đợi.

### 5. Những lưu ý quan trọng

**5.1. Chi phí và hạn mức miễn phí (Free Tier)**

Theo trang giá của AWS, EventBridge Scheduler cung cấp hạn mức miễn phí lên đến 14 triệu lượt gọi mỗi tháng. Khi vượt hạn mức, chi phí được tính dựa trên số lượt gọi và AWS Region được sử dụng.

Đối với bài thực hành của sinh viên, dự án học thuật và ứng dụng có số lượng tác vụ lập lịch tương đối ít, hạn mức này rất hữu ích để thử nghiệm.

Tuy nhiên, cần lưu ý rằng các dịch vụ đích như Lambda, ECS, SQS và CloudWatch có thể phát sinh chi phí riêng. Vì vậy, không nên mặc định rằng toàn bộ quy trình tự động hóa hoàn toàn miễn phí.

**5.2. So sánh EventBridge Scheduler và EventBridge Rules**

Trước đây, nhiều lập trình viên sử dụng EventBridge Rules để tạo các tác vụ theo lịch. Tuy nhiên, hai tính năng này có mục đích khác nhau:

- **EventBridge Scheduler:** Được thiết kế chuyên cho các tác vụ lập lịch độc lập. Hỗ trợ lịch chạy một lần, Rate, Cron cùng với Retry Policy, DLQ và Flexible Time Window.
- **EventBridge Rules:** Chủ yếu dùng để lọc sự kiện trên Event Bus và chuyển các sự kiện phù hợp đến dịch vụ đích dựa trên Event Patterns. Rules cũng hỗ trợ Scheduled Rules.

AWS khuyến nghị dùng EventBridge Scheduler cho các nhu cầu lập lịch mới nhờ những tính năng chuyên biệt và khả năng mở rộng tốt hơn.

**5.3. Các thực hành tốt về bảo mật và vận hành**

- Chỉ cấp cho IAM Execution Role những quyền tối thiểu cần thiết.
- Không tắt Retry Policy và DLQ khi chưa cân nhắc mức độ quan trọng của tác vụ theo lịch.
- Theo dõi CloudWatch Metrics để phát hiện các lần gọi thất bại.
- Xóa hoặc cấu hình tự động xóa những One-time Schedule đã hoàn tất nếu không còn cần thiết.
- Kiểm tra chi phí của cả Scheduler và các dịch vụ đích được gọi.

### 6. Kết luận

Amazon EventBridge Scheduler là một dịch vụ gọn nhẹ nhưng giải quyết vấn đề rất phổ biến trong phát triển ứng dụng: tự động thực hiện tác vụ theo lịch mà không phải duy trì máy chủ chuyên dụng.

Nhờ khả năng tích hợp với nhiều dịch vụ AWS, hỗ trợ các kiểu lập lịch khác nhau cùng Retry Policy, Dead-letter Queue và Flexible Time Window, Scheduler giúp đơn giản hóa việc triển khai các quy trình tự động hóa.

Đối với dự án sinh viên và ứng dụng serverless, đây là dịch vụ đáng để tìm hiểu và áp dụng. Thay vì tự xây dựng hệ thống lập lịch từ đầu, lập trình viên có thể tận dụng dịch vụ do AWS quản lý để rút ngắn thời gian phát triển và tập trung vào các chức năng cốt lõi của ứng dụng.

Cảm ơn bạn đã đọc bài viết! Nếu bạn đã sử dụng EventBridge Scheduler trong dự án hoặc có kinh nghiệm tối ưu các tác vụ lập lịch trên AWS, hãy chia sẻ suy nghĩ và kinh nghiệm thực tế của mình nhé!

### 7. Tài liệu tham khảo

1. **Tài liệu AWS – Amazon EventBridge Scheduler là gì?**
   https://docs.aws.amazon.com/scheduler/latest/UserGuide/what-is-scheduler.html

2. **Tài liệu AWS – Các kiểu lập lịch trong EventBridge Scheduler**
   https://docs.aws.amazon.com/scheduler/latest/UserGuide/schedule-types.html

3. **Tài liệu AWS – Bắt đầu sử dụng EventBridge Scheduler**
   https://docs.aws.amazon.com/scheduler/latest/UserGuide/getting-started.html

4. **Tài liệu AWS – Cấu hình Flexible Time Window**
   https://docs.aws.amazon.com/scheduler/latest/UserGuide/managing-schedule-flexible-time-windows.html

5. **Tài liệu AWS – Quản lý lịch**
   https://docs.aws.amazon.com/scheduler/latest/UserGuide/managing-schedule.html

6. **Bảng giá AWS – Amazon EventBridge**
   https://aws.amazon.com/eventbridge/pricing/
