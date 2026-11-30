---
title: "AWS Lambda & IAM - Tạo hàm Writer/Reader và phân quyền"
date: 2026-11-29
weight: 2
chapter: false
pre: "<b> 5.4.2. </b>"
---
Sau khi hoàn thành việc tạo bảng DynamoDB `DriverMonitoringEvents`, bước tiếp theo là triển khai tầng xử lý dữ liệu Serverless bằng **AWS Lambda** và cấu hình quyền truy cập thông qua **AWS IAM**.

Để tuân thủ nguyên tắc **Phân tách trách nhiệm (Separation of Concerns)** và **Đặc quyền tối thiểu (Least Privilege)** trong AWS Well-Architected Framework, tầng xử lý Serverless của hệ thống **FCAJ (Driver Drowsiness Monitoring System)** được chia thành hai hàm AWS Lambda độc lập, sử dụng runtime **Python 3.12**:

1. **`DriverEventWriter` (`POST /events`):** Tiếp nhận dữ liệu JSON từ thiết bị Edge, kiểm tra và chuẩn hóa dữ liệu, chuyển đổi các giá trị số thực (`float`) sang `Decimal` để tương thích với DynamoDB, sau đó lưu sự kiện bằng thao tác `put_item`.
2. **`DriverEventReader` (`GET /events`):** Truy vấn các sự kiện từ bảng `DriverMonitoringEvents`, chuẩn hóa dữ liệu để trả về cho React Dashboard và hỗ trợ lọc theo `driver_id` hoặc giới hạn số lượng bản ghi thông qua tham số `limit` (tối đa 5000 bản ghi).

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/08-aws-lambda-functions.png" alt="Danh sách hai hàm AWS Lambda DriverEventWriter và DriverEventReader" style="width: 92%; max-width: 1020px; border-radius: 8px;">
  <p><em>Hình 3. Hai hàm AWS Lambda DriverEventWriter và DriverEventReader sử dụng runtime Python 3.12 tại Region ap-southeast-1.</em></p>
</div>

---

## 1. Cấu hình AWS IAM Execution Role

Mỗi hàm AWS Lambda cần có một **IAM Execution Role** để xác định những tài nguyên và thao tác mà hàm được phép truy cập.

Trong FCAJ, các hàm Lambda cần thực hiện hai nhóm thao tác chính:

- **Amazon DynamoDB:** Truy cập bảng `DriverMonitoringEvents` để ghi hoặc đọc dữ liệu sự kiện.
- **Amazon CloudWatch Logs:** Ghi log trong quá trình thực thi, hỗ trợ theo dõi và xử lý lỗi.

Policy IAM tham khảo cho các quyền DynamoDB và CloudWatch Logs:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DynamoDBDriverEventsAccess",
      "Effect": "Allow",
      "Action": [
        "dynamodb:PutItem",
        "dynamodb:GetItem",
        "dynamodb:Query",
        "dynamodb:Scan",
        "dynamodb:UpdateItem"
      ],
      "Resource": "arn:aws:dynamodb:ap-southeast-1:*:table/DriverMonitoringEvents"
    },
    {
      "Sid": "CloudWatchLogsWriteAccess",
      "Effect": "Allow",
      "Action": [
        "logs:CreateLogGroup",
        "logs:CreateLogStream",
        "logs:PutLogEvents"
      ],
      "Resource": "arn:aws:logs:ap-southeast-1:*:*"
    }
  ]
}
```

**Giải thích các nhóm quyền:**

| Nhóm quyền | Action | Mục đích |
|---|---|---|
| DynamoDB | `dynamodb:PutItem` | Ghi sự kiện mới vào bảng |
| DynamoDB | `dynamodb:GetItem` | Đọc một bản ghi theo khóa chính |
| DynamoDB | `dynamodb:Query` | Truy vấn sự kiện theo `driver_id` |
| DynamoDB | `dynamodb:Scan` | Đọc dữ liệu trên bảng khi cần truy xuất tổng quát |
| DynamoDB | `dynamodb:UpdateItem` | Cập nhật thông tin của bản ghi |
| CloudWatch Logs | `logs:CreateLogGroup` | Tạo nhóm log |
| CloudWatch Logs | `logs:CreateLogStream` | Tạo luồng log |
| CloudWatch Logs | `logs:PutLogEvents` | Ghi log trong quá trình Lambda thực thi |

**Lưu ý về Least Privilege:** Policy trên tổng hợp các quyền cần thiết cho cả hai hàm để minh họa cấu hình. Khi triển khai thực tế, nên tạo Execution Role riêng cho từng hàm: `DriverEventWriter` chỉ cần quyền `dynamodb:PutItem` và quyền ghi CloudWatch Logs; `DriverEventReader` cần `dynamodb:Query`, `dynamodb:Scan` và quyền ghi CloudWatch Logs. Chỉ bổ sung quyền khác khi mã nguồn thực sự cần sử dụng.

---

## 2. Triển khai mã nguồn Hàm 1: `DriverEventWriter`

Hàm `DriverEventWriter` chịu trách nhiệm tiếp nhận dữ liệu sự kiện từ API Gateway thông qua endpoint `POST /events`, sau đó lưu dữ liệu vào bảng DynamoDB `DriverMonitoringEvents`.

Các chức năng chính:

- Nhận nội dung JSON từ request body.
- Đọc `driver_id` từ dữ liệu gửi lên; hỗ trợ cả hai tên trường `driver_id` và `driverId`.
- Tự động gán `timestamp` theo UTC nếu dữ liệu không cung cấp.
- Tự động tạo `event_id` nếu dữ liệu không cung cấp.
- Chuyển đổi các giá trị số thực sang `Decimal` để tương thích với DynamoDB.
- Ghi dữ liệu vào bảng bằng thao tác `put_item`.
- Trả về HTTP status code `201` khi lưu thành công.

### Mã nguồn `lambda_function.py`

```python
import json
import os
import uuid
from datetime import datetime, timezone
from decimal import Decimal

import boto3

TABLE_NAME = os.environ.get("TABLE_NAME", "DriverMonitoringEvents")

dynamodb = boto3.resource("dynamodb")
table = dynamodb.Table(TABLE_NAME)

CORS_HEADERS = {
    "Content-Type": "application/json",
    "Access-Control-Allow-Origin": "*",
    "Access-Control-Allow-Methods": "OPTIONS,POST,GET",
    "Access-Control-Allow-Headers": "Content-Type,Authorization,X-Driver-Id"
}


def to_decimal(obj):
    return json.loads(json.dumps(obj), parse_float=Decimal)


def lambda_handler(event, context):
    try:
        raw_body = event.get("body") or "{}"
        payload = json.loads(raw_body) if isinstance(raw_body, str) else raw_body

        driver_id = str(
            payload.get("driver_id")
            or payload.get("driverId")
            or "DRV-001"
        ).strip()

        timestamp = str(
            payload.get("timestamp")
            or datetime.now(timezone.utc).isoformat()
        )

        event_id = str(
            payload.get("event_id")
            or f"evt_{uuid.uuid4().hex[:10]}"
        )

        item = to_decimal({
            **payload,
            "driver_id": driver_id,
            "timestamp": timestamp,
            "event_id": event_id,
            "synced_at": datetime.now(timezone.utc).isoformat()
        })

        table.put_item(Item=item)

        return {
            "statusCode": 201,
            "headers": CORS_HEADERS,
            "body": json.dumps({
                "status": "success",
                "message": "Driver event persisted to Amazon DynamoDB",
                "driver_id": driver_id,
                "timestamp": timestamp,
                "event_id": event_id
            })
        }

    except Exception as exc:
        print(f"[DriverEventWriter ERROR] {exc}")

        return {
            "statusCode": 500,
            "headers": CORS_HEADERS,
            "body": json.dumps({
                "status": "error",
                "message": str(exc)
            })
        }
```

Sau khi triển khai, hàm sẽ nhận dữ liệu sự kiện từ API Gateway, chuẩn hóa các trường cần thiết và ghi bản ghi vào bảng DynamoDB. Nếu quá trình xử lý gặp lỗi, Lambda ghi thông tin lỗi vào CloudWatch Logs và trả về HTTP status code `500`.

---

## 3. Triển khai mã nguồn Hàm 2: `DriverEventReader`

Hàm `DriverEventReader` chịu trách nhiệm xử lý yêu cầu đọc dữ liệu thông qua endpoint `GET /events`.

Hàm truy xuất các bản ghi từ bảng `DriverMonitoringEvents`, hỗ trợ lọc theo mã tài xế và giới hạn số lượng bản ghi trả về.

Các chức năng chính:

- Đọc tham số truy vấn `driver_id` và `limit` từ query string.
- Sử dụng `Query` khi có `driver_id` để truy vấn lịch sử sự kiện của một tài xế.
- Sử dụng `Scan` khi không có `driver_id` để lấy dữ liệu tổng quát.
- Tiếp tục đọc các trang dữ liệu khi sử dụng `Scan` cho đến khi đạt giới hạn yêu cầu hoặc không còn dữ liệu.
- Loại bỏ các bản ghi nội bộ có `driver_id` bắt đầu bằng `__fcaj_`.
- Sắp xếp sự kiện theo thời gian giảm dần, đưa sự kiện mới nhất lên đầu.
- Chuyển đổi kiểu `Decimal` sang kiểu số JSON trước khi trả kết quả.

### Mã nguồn `lambda_function.py`

```python
import json
import os
from decimal import Decimal

import boto3
from boto3.dynamodb.conditions import Key

TABLE_NAME = os.environ.get("TABLE_NAME", "DriverMonitoringEvents")

dynamodb = boto3.resource("dynamodb")
table = dynamodb.Table(TABLE_NAME)

CORS_HEADERS = {
    "Content-Type": "application/json",
    "Access-Control-Allow-Origin": "*",
    "Access-Control-Allow-Methods": "OPTIONS,POST,GET",
    "Access-Control-Allow-Headers": "Content-Type,Authorization,X-Driver-Id"
}


class DecimalEncoder(json.JSONEncoder):
    def default(self, obj):
        if isinstance(obj, Decimal):
            return float(obj) if obj % 1 != 0 else int(obj)

        return super().default(obj)


def lambda_handler(event, context):
    try:
        params = event.get("queryStringParameters") or {}

        driver_id = params.get("driver_id")
        limit = min(max(int(params.get("limit", 5000)), 1), 5000)

        if driver_id:
            resp = table.query(
                KeyConditionExpression=Key("driver_id").eq(driver_id),
                ScanIndexForward=False,
                Limit=limit
            )

            items = resp.get("Items", [])

        else:
            resp = table.scan(Limit=limit)
            items = resp.get("Items", [])

            while "LastEvaluatedKey" in resp and len(items) < limit:
                resp = table.scan(
                    ExclusiveStartKey=resp["LastEvaluatedKey"],
                    Limit=limit - len(items)
                )

                items.extend(resp.get("Items", []))

        # Remove internal system records
        events = [
            it for it in items
            if not str(it.get("driver_id", "")).startswith("__fcaj_")
        ]

        # Sort events from newest to oldest
        events.sort(
            key=lambda x: str(x.get("timestamp", "")),
            reverse=True
        )

        return {
            "statusCode": 200,
            "headers": CORS_HEADERS,
            "body": json.dumps({
                "status": "success",
                "count": len(events),
                "events": events[:limit]
            }, cls=DecimalEncoder)
        }

    except Exception as exc:
        print(f"[DriverEventReader ERROR] {exc}")

        return {
            "statusCode": 500,
            "headers": CORS_HEADERS,
            "body": json.dumps({
                "status": "error",
                "message": str(exc)
            })
        }
```

Trong hàm Reader, khi request có tham số `driver_id`, hệ thống sử dụng `KeyConditionExpression` để truy vấn dữ liệu theo Partition Key. Tham số `ScanIndexForward=False` giúp DynamoDB trả về các sự kiện theo thứ tự Sort Key giảm dần.

Khi không có `driver_id`, hàm sử dụng `Scan` để đọc dữ liệu tổng quát. Các bản ghi thuộc những phân vùng hệ thống nội bộ có tiền tố `__fcaj_` sẽ được loại bỏ trước khi trả kết quả cho Dashboard.

**Lưu ý:** Mã nguồn trên xử lý phân trang cho thao tác `Scan`. Với nhánh `Query`, nếu số lượng dữ liệu vượt quá một trang kết quả của DynamoDB, cần bổ sung xử lý `LastEvaluatedKey` nếu muốn lấy đầy đủ tất cả bản ghi trong giới hạn yêu cầu.

---

## 4. Deploy và kiểm tra hai hàm AWS Lambda

Sau khi hoàn tất mã nguồn cho từng hàm, thực hiện triển khai trên AWS Lambda Console.

**Bước 1: Deploy mã nguồn**

- Mở hàm `DriverEventWriter`.
- Truy cập tab **Code**.
- Dán mã nguồn vào file `lambda_function.py`.
- Nhấn **Deploy** để triển khai phiên bản mới nhất.
- Thực hiện tương tự với hàm `DriverEventReader`.

**Bước 2: Kiểm tra cấu hình Runtime**

Trong phần **Runtime settings**, xác nhận:

| Configuration | Value |
|---|---|
| Runtime | Python 3.12 |
| Handler | `lambda_function.lambda_handler` |
| Environment variable | `TABLE_NAME` |
| Environment variable value | `DriverMonitoringEvents` |

Nếu không khai báo biến môi trường `TABLE_NAME`, mã nguồn sẽ sử dụng giá trị mặc định `DriverMonitoringEvents`.

**Bước 3: Kiểm tra IAM Execution Role**

- Mở tab **Configuration** của từng hàm Lambda.
- Chọn **Permissions**.
- Kiểm tra Execution Role được gắn với hàm.
- Xác nhận Role có quyền truy cập bảng DynamoDB và ghi log vào CloudWatch Logs theo đúng chức năng của hàm.

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/09-lambda-code-iam-role.png" alt="Mã nguồn AWS Lambda và cấu hình IAM Execution Role" style="width: 92%; max-width: 1020px; border-radius: 8px;">
  <p><em>Hình 4. Mã nguồn Python 3.12 của AWS Lambda tương tác với bảng DynamoDB DriverMonitoringEvents và cấu hình IAM Execution Role trên AWS Console.</em></p>
</div>

---

## 5. Kết quả triển khai và vai trò trong kiến trúc FCAJ

Sau khi hoàn thành cấu hình, hệ thống có hai hàm AWS Lambda độc lập đảm nhiệm hai nhiệm vụ xử lý dữ liệu khác nhau:

| Thành phần | Chức năng | Phương thức API |
|---|---|---|
| `DriverEventWriter` | Tiếp nhận, chuẩn hóa và lưu sự kiện vào DynamoDB | `POST /events` |
| `DriverEventReader` | Truy vấn và trả về lịch sử sự kiện từ DynamoDB | `GET /events` |
| AWS IAM | Quản lý quyền truy cập tài nguyên AWS của Lambda | Execution Role |
| Amazon CloudWatch Logs | Lưu log và thông tin lỗi trong quá trình thực thi | Logging |

**Luồng xử lý dữ liệu trong FCAJ:**

1. Local Edge AI phát hiện hành vi bất thường của tài xế và tạo dữ liệu sự kiện.
2. Thiết bị Edge gửi dữ liệu lên Cloud thông qua API Gateway.
3. API Gateway chuyển request `POST /events` đến `DriverEventWriter`.
4. `DriverEventWriter` chuẩn hóa dữ liệu và lưu sự kiện vào DynamoDB.
5. Khi Dashboard cần hiển thị lịch sử sự kiện, API Gateway chuyển request `GET /events` đến `DriverEventReader`.
6. `DriverEventReader` truy vấn DynamoDB và trả dữ liệu JSON về Dashboard.

**Kết quả đạt được:**

- Triển khai hai hàm AWS Lambda độc lập trên runtime Python 3.12.
- Hoàn thiện chức năng ghi sự kiện bằng `DriverEventWriter`.
- Hoàn thiện chức năng đọc và lọc dữ liệu bằng `DriverEventReader`.
- Tích hợp AWS IAM Execution Role để kiểm soát quyền truy cập DynamoDB và CloudWatch Logs.
- Chuẩn hóa dữ liệu số thực bằng `Decimal` để tương thích với DynamoDB.
- Chuẩn bị tầng xử lý dữ liệu cho việc tích hợp API Gateway và React Dashboard.

**Kết luận:** Việc triển khai AWS Lambda kết hợp với AWS IAM hoàn thiện tầng xử lý Serverless của FCAJ. Hai hàm Writer và Reader giúp tách biệt chức năng ghi và đọc dữ liệu, trong khi IAM kiểm soát quyền truy cập vào các tài nguyên AWS. Đây là nền tảng để tiếp tục tích hợp API Gateway và kết nối dữ liệu Cloud với giao diện giám sát.
