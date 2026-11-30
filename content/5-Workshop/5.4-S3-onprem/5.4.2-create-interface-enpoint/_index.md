---
title: "AWS Lambda & IAM - Create Writer/Reader Functions and Configure Permissions"
date: 2026-11-29
weight: 2
chapter: false
pre: "<b> 5.4.2. </b>"
---
After creating the `DriverMonitoringEvents` table in Amazon DynamoDB, the next step is to implement the Serverless processing layer using **AWS Lambda** and configure resource access permissions through **AWS IAM**.

To follow the principles of **Separation of Concerns** and **Least Privilege** in the AWS Well-Architected Framework, the Serverless processing layer of the **FCAJ (Driver Drowsiness Monitoring System)** is divided into two independent AWS Lambda functions running on the **Python 3.12** runtime:

1. **`DriverEventWriter` (`POST /events`):** Receives JSON payloads from the Edge device, validates and normalizes the data, converts floating-point values (`float`) into `Decimal` for DynamoDB compatibility, and stores the event using the `put_item` operation.
2. **`DriverEventReader` (`GET /events`):** Retrieves events from the `DriverMonitoringEvents` table, prepares the data for the React Dashboard, and supports filtering by `driver_id` or limiting the number of returned records through the `limit` parameter (up to 5000 records).

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/08-aws-lambda-functions.png" alt="AWS Lambda DriverEventWriter and DriverEventReader functions" style="width: 92%; max-width: 1020px; border-radius: 8px;">
  <p><em>Figure 3. The two AWS Lambda functions, DriverEventWriter and DriverEventReader, running on Python 3.12 in the ap-southeast-1 Region.</em></p>
</div>

---

## 1. Configure AWS IAM Execution Roles

Each AWS Lambda function requires an **IAM Execution Role** to define which AWS resources and operations it is allowed to access.

In FCAJ, the Lambda functions need to perform two main groups of operations:

- **Amazon DynamoDB:** Access the `DriverMonitoringEvents` table to write or retrieve monitoring event data.
- **Amazon CloudWatch Logs:** Write execution logs to support monitoring and troubleshooting.

The following IAM policy illustrates the DynamoDB and CloudWatch Logs permissions:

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

**Explanation of the permission groups:**

| Service | Action | Purpose |
|---|---|---|
| DynamoDB | `dynamodb:PutItem` | Write a new event to the table |
| DynamoDB | `dynamodb:GetItem` | Retrieve an individual item using its primary key |
| DynamoDB | `dynamodb:Query` | Query events using `driver_id` |
| DynamoDB | `dynamodb:Scan` | Read table records for general retrieval |
| DynamoDB | `dynamodb:UpdateItem` | Update an existing item |
| CloudWatch Logs | `logs:CreateLogGroup` | Create a log group |
| CloudWatch Logs | `logs:CreateLogStream` | Create a log stream |
| CloudWatch Logs | `logs:PutLogEvents` | Write execution logs |

**Least Privilege note:** The policy above combines the permissions required by both functions for demonstration purposes. In an actual deployment, separate Execution Roles should be created for each function. `DriverEventWriter` only needs `dynamodb:PutItem` and CloudWatch Logs permissions, while `DriverEventReader` needs `dynamodb:Query`, `dynamodb:Scan`, and CloudWatch Logs permissions. Additional permissions should only be granted when required by the function's implementation.

---

## 2. Implement Function 1: `DriverEventWriter`

The `DriverEventWriter` function is responsible for receiving event data from API Gateway through the `POST /events` endpoint and storing it in the `DriverMonitoringEvents` DynamoDB table.

Its main responsibilities include:

- Receiving JSON data from the request body.
- Reading `driver_id` from the incoming payload and supporting both `driver_id` and `driverId` field names.
- Automatically assigning a UTC `timestamp` if it is not provided.
- Generating an `event_id` if it is missing.
- Converting floating-point values into `Decimal` to ensure compatibility with DynamoDB.
- Writing the event record to the table using the `put_item` operation.
- Returning HTTP status code `201` when the event is successfully stored.

### Source Code: `lambda_function.py`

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

After deployment, the function receives event data from API Gateway, normalizes the required fields, and writes the record to DynamoDB. If an error occurs during execution, Lambda writes the error information to CloudWatch Logs and returns HTTP status code `500`.

---

## 3. Implement Function 2: `DriverEventReader`

The `DriverEventReader` function handles data retrieval requests through the `GET /events` endpoint.

It retrieves records from the `DriverMonitoringEvents` table and supports filtering by driver identifier and limiting the number of returned records.

Its main responsibilities include:

- Reading the `driver_id` and `limit` query string parameters.
- Using the `Query` operation when `driver_id` is provided to retrieve a specific driver's event history.
- Using the `Scan` operation when no `driver_id` is provided to retrieve general table records.
- Continuing to retrieve additional pages when using `Scan` until the requested limit is reached or no more records are available.
- Excluding internal system records whose `driver_id` starts with `__fcaj_`.
- Sorting events in descending timestamp order so that the newest events appear first.
- Converting `Decimal` values into JSON-compatible numeric values before returning the response.

### Source Code: `lambda_function.py`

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

In the Reader function, when the request includes a `driver_id` parameter, the system uses `KeyConditionExpression` to query records by the Partition Key. The `ScanIndexForward=False` parameter instructs DynamoDB to return records in descending Sort Key order.

When no `driver_id` is provided, the function uses `Scan` to retrieve general table records. Internal system records with the `__fcaj_` prefix are excluded before the response is returned to the Dashboard.

**Note:** The code above implements pagination for the `Scan` operation. For the `Query` branch, if the result exceeds one DynamoDB response page, additional `LastEvaluatedKey` handling is required to retrieve all records within the requested limit.

---

## 4. Deploy and Verify the AWS Lambda Functions

After completing the source code for both functions, deploy them through the AWS Lambda Console.

**Step 1: Deploy the Source Code**

- Open the `DriverEventWriter` function.
- Navigate to the **Code** tab.
- Paste the source code into `lambda_function.py`.
- Click **Deploy** to publish the latest version.
- Repeat the same process for `DriverEventReader`.

**Step 2: Verify Runtime Settings**

Under **Runtime settings**, verify the following configuration:

| Configuration | Value |
|---|---|
| Runtime | Python 3.12 |
| Handler | `lambda_function.lambda_handler` |
| Environment variable | `TABLE_NAME` |
| Environment variable value | `DriverMonitoringEvents` |

If the `TABLE_NAME` environment variable is not configured, the source code uses `DriverMonitoringEvents` as its default value.

**Step 3: Verify IAM Execution Roles**

- Open the **Configuration** tab of each Lambda function.
- Select **Permissions**.
- Check the Execution Role attached to the function.
- Verify that the Role has the required permissions to access DynamoDB and write logs to CloudWatch Logs according to the function's responsibilities.

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/09-lambda-code-iam-role.png" alt="AWS Lambda source code and IAM Execution Role configuration" style="width: 92%; max-width: 1020px; border-radius: 8px;">
  <p><em>Figure 4. Python 3.12 AWS Lambda source code interacting with the DriverMonitoringEvents DynamoDB table and IAM Execution Role configuration in the AWS Console.</em></p>
</div>

---

## 5. Deployment Results and Role in the FCAJ Architecture

After completing the configuration, the system has two independent AWS Lambda functions responsible for different data processing operations:

| Component | Responsibility | API Method |
|---|---|---|
| `DriverEventWriter` | Receives, normalizes, and stores monitoring events in DynamoDB | `POST /events` |
| `DriverEventReader` | Queries and returns event history from DynamoDB | `GET /events` |
| AWS IAM | Manages AWS resource access permissions for Lambda | Execution Role |
| Amazon CloudWatch Logs | Stores execution logs and error information | Logging |

**Data Processing Flow in FCAJ:**

1. Local Edge AI detects abnormal driver behavior and generates an event record.
2. The Edge device sends the event data to the Cloud through API Gateway.
3. API Gateway forwards the `POST /events` request to `DriverEventWriter`.
4. `DriverEventWriter` normalizes the data and stores the event in DynamoDB.
5. When the Dashboard needs to display event history, API Gateway forwards the `GET /events` request to `DriverEventReader`.
6. `DriverEventReader` queries DynamoDB and returns the JSON data to the Dashboard.

**Implementation Results:**

- Successfully deployed two independent AWS Lambda functions using Python 3.12.
- Implemented event-writing functionality through `DriverEventWriter`.
- Implemented data retrieval and filtering through `DriverEventReader`.
- Integrated AWS IAM Execution Roles to control access to DynamoDB and CloudWatch Logs.
- Converted floating-point values into `Decimal` to ensure compatibility with DynamoDB.
- Prepared the data processing layer for API Gateway integration and the React Dashboard.

**Conclusion:** Implementing AWS Lambda together with AWS IAM completes the Serverless processing layer of FCAJ. The separate Writer and Reader functions distinguish data-writing and data-reading responsibilities, while IAM controls access to AWS resources. This provides the foundation for integrating API Gateway and connecting Cloud data to the monitoring interface.
