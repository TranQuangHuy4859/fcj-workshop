---
title: "Amazon API Gateway & CloudWatch - Configure HTTP API, CORS and Alarms"
date: 2026-11-29
weight: 3
chapter: false
pre: "<b> 5.4.3. </b>"
---
In this step, the system implements **AWS Service 3 (Amazon API Gateway)** to provide HTTPS communication endpoints for the Edge device and Web interface, together with **AWS Service 4 (Amazon CloudWatch Logs & CloudWatch Alarms)** to monitor system activity, latency, and operational errors across the FCAJ Serverless architecture.

Amazon API Gateway serves as the entry point for external HTTP requests and routes them to the corresponding AWS Lambda functions. Meanwhile, Amazon CloudWatch provides execution logging and alarm configuration to detect issues when system metrics exceed predefined thresholds.

---

## 1. AWS Service 3: Amazon API Gateway – Create HTTP API (`fcaj-driver-monitoring-api`)

In FCAJ, **Amazon API Gateway HTTP API** provides HTTPS endpoints for the Edge device and React Dashboard. HTTP API is suitable for Serverless architectures because it offers a simpler deployment model and generally lower costs than REST API for common HTTP integration requirements.

### Configure Routes and Lambda Integrations

**Step 1: Create an HTTP API**

- Sign in to the **AWS Management Console**.
- Switch the Region to `Asia Pacific (Singapore) – ap-southeast-1`.
- Search for and open **Amazon API Gateway**.
- Select **Create API**.
- Under **HTTP API**, click **Build**.

**Step 2: Configure the API Name**

Configure the following API details:

| Configuration | Value |
|---|---|
| API type | HTTP API |
| API name | `fcaj-driver-monitoring-api` |
| Region | `ap-southeast-1` |
| API ID | `o0ffwvi2v5` |

**Step 3: Configure Routes and Lambda Integrations**

Create two Routes using the same `/events` path but different HTTP methods and Lambda Integrations:

| Route | Lambda Integration | Responsibility |
|---|---|---|
| `POST /events` | `DriverEventWriter` | Receives monitoring events from the Edge device or browser and forwards them to Lambda for storage in DynamoDB |
| `GET /events` | `DriverEventReader` | Retrieves event history and provides data for the Cloud Sync, Event Logs, and Analytics pages |

For each Route:

- Select **Create** or **Add route**.
- Enter the corresponding HTTP method and path.
- Select the Lambda Integration.
- Specify the correct Lambda function.
- Save the Route configuration.

**Step 4: Configure the Stage**

Keep the default Stage as `$default` and enable **Auto-deploy** so that configuration changes are automatically deployed.

After configuration, the API Invoke URL is:

`https://o0ffwvi2v5.execute-api.ap-southeast-1.amazonaws.com`

The complete endpoints are:

- `POST https://o0ffwvi2v5.execute-api.ap-southeast-1.amazonaws.com/events`
- `GET https://o0ffwvi2v5.execute-api.ap-southeast-1.amazonaws.com/events`

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/10-api-gateway-routes.png" alt="Amazon API Gateway POST events and GET events Routes configuration" style="width: 92%; max-width: 1020px; border-radius: 8px;">
  <p><em>Figure 5. Configuration of the POST /events and GET /events Routes in the fcaj-driver-monitoring-api HTTP API, integrated with DriverEventWriter and DriverEventReader respectively.</em></p>
</div>

---

## 2. Configure Cross-Origin Resource Sharing (CORS) on API Gateway

In FCAJ, the React Dashboard is deployed through Amazon CloudFront using the following domain:

`https://di8pw2yp8likv.cloudfront.net`

Additionally, during development and testing, the local frontend environment needs to access the API directly from:

`http://localhost:5173`

Because the frontend and API Gateway use different domains, browsers apply the **Cross-Origin Resource Sharing (CORS)** mechanism to control requests between different origins.

For requests that require preflight validation, the browser may send a **Preflight OPTIONS request** to verify whether the API allows the requested origin, HTTP method, and headers.

### CORS Configuration Steps

**Step 1: Access CORS Settings**

- Open the `fcaj-driver-monitoring-api` API in Amazon API Gateway.
- Under the **Develop** menu, select **CORS**.

**Step 2: Configure CORS Parameters**

Set the following parameters:

| Configuration | Value |
|---|---|
| Access-Control-Allow-Origin | `*` or explicitly specified origins |
| Allowed Origins (when restricted) | `https://di8pw2yp8likv.cloudfront.net`, `http://localhost:5173` |
| Access-Control-Allow-Headers | `content-type`, `authorization`, `x-driver-id` |
| Access-Control-Allow-Methods | `GET`, `POST`, `OPTIONS` |
| Access-Control-Max-Age | `300` seconds |

**Step 3: Save the Configuration**

- Review all configured values.
- Click **Save** to apply the CORS configuration.
- If Auto-deploy is disabled for the Stage, redeploy the API to apply the changes.

This configuration allows the CloudFront frontend and local development environment to send requests to API Gateway using the configured origins, methods, and headers.

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/11-api-gateway-cors.png" alt="Amazon API Gateway CORS configuration" style="width: 92%; max-width: 1020px; border-radius: 8px;">
  <p><em>Figure 6. CORS configuration on Amazon API Gateway to allow the CloudFront frontend and local development environment to send requests to FCAJ endpoints.</em></p>
</div>

---

## 3. AWS Service 4: Amazon CloudWatch – Monitor Logs, Metrics and CloudWatch Alarms

After deploying API Gateway and connecting it to the two Lambda functions, the system needs a monitoring mechanism to detect potential issues during data processing.

**Amazon CloudWatch** is used to monitor Lambda function activity, store execution logs, and configure alarms based on important metrics from AWS Lambda and API Gateway.

In FCAJ, monitoring focuses on three main areas:

- **Execution Logs:** Track Lambda execution processes and error information.
- **Metrics:** Monitor error counts, latency, and request processing status.
- **CloudWatch Alarms:** Automatically trigger alerts when monitored metrics exceed configured thresholds.

### A. Monitor Execution Logs Using CloudWatch Log Groups

Each AWS Lambda function has a corresponding Log Group in Amazon CloudWatch Logs. Whenever `DriverEventWriter` or `DriverEventReader` is invoked, Lambda automatically records operational information such as:

- `START RequestId`: Indicates the beginning of a Lambda invocation.
- Information explicitly written through `print()` statements in the source code.
- `END RequestId`: Indicates the end of the invocation.
- `REPORT`: Execution summary, including `Duration`, `Billed Duration`, and `Max Memory Used`.

The two Log Groups used in FCAJ are:

| Lambda Function | CloudWatch Log Group |
|---|---|
| `DriverEventWriter` | `/aws/lambda/DriverEventWriter` |
| `DriverEventReader` | `/aws/lambda/DriverEventReader` |

**Steps to Inspect Log Groups:**

1. Open **Amazon CloudWatch** in the AWS Console.
2. Navigate to **Logs** → **Log groups**.
3. Search for `/aws/lambda/DriverEventWriter`.
4. Open the Log Group and select the latest Log Stream.
5. Inspect execution information and any errors.
6. Repeat the same process for `/aws/lambda/DriverEventReader`.

These logs help identify execution duration, memory usage, and potential causes of failures when Lambda cannot process a request successfully.

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/14-cloudwatch-logs.png" alt="CloudWatch Log Groups monitoring two AWS Lambda functions" style="width: 92%; max-width: 1020px; border-radius: 8px;">
  <p><em>Figure 7. Monitoring the /aws/lambda/DriverEventWriter and /aws/lambda/DriverEventReader Log Groups in Amazon CloudWatch.</em></p>
</div>

### B. Configure CloudWatch Alarms – Automated Operational Alerts

In addition to execution logging, FCAJ uses **CloudWatch Alarms** to monitor important metrics and detect potential issues in the Cloud processing pipeline.

Three CloudWatch Alarms are configured as follows:

| CloudWatch Alarm | Namespace / Metric | Trigger Condition | Operational Purpose |
|---|---|---|---|
| `FCAJ-Lambda-Writer-Errors-Alarm` | `AWS/Lambda` → `Errors` (`DriverEventWriter`) | `Errors >= 1` within 1 minute, 1/1 datapoint | Detects when the Writer function encounters an error while storing events in DynamoDB |
| `FCAJ-APIGW-5XX-ServerError-Alarm` | `AWS/ApiGateway` → `5xx` (`ApiId: o0ffwvi2v5`) | `5xx > 0` within 5 minutes | Detects server-side errors or integration failures during request processing |
| `FCAJ-APIGW-Latency-High-Alarm` | `AWS/ApiGateway` → `Latency` (p95) | p95 Latency > 1500 ms within 5 minutes | Detects increased API latency that may affect Cloud synchronization time |

**Explanation of Monitoring Metrics:**

- **Lambda Errors:** Counts the number of Lambda invocations that end with an error. This metric helps identify failures during event processing and data storage.
- **API Gateway 5xx:** Monitors server-side error responses, which may be associated with Lambda integration failures or request processing issues.
- **API Gateway Latency (p95):** Measures the 95th percentile of API response latency. When p95 exceeds 1500 ms, a significant portion of requests may be experiencing higher-than-expected response times.

#### Steps to Create CloudWatch Alarms Using AWS Console

**Step 1: Access CloudWatch Alarms**

- Open **Amazon CloudWatch**.
- Select **Alarms** → **All alarms**.
- Click **Create alarm**.

**Step 2: Select a Metric**

- Click **Select metric**.
- Choose the appropriate Namespace:
  - `AWS/Lambda` for Lambda Errors.
  - `AWS/ApiGateway` for API Gateway metrics.
- Select the relevant Metric and Dimension for the Lambda function or API ID.
- Click **Select metric** to continue.

**Step 3: Configure Alarm Conditions**

Configure Statistic, Period, Threshold, and Evaluation periods according to the three Alarm definitions above.

For the latency Alarm, select the **p95 percentile** statistic instead of relying only on Average, so that requests with higher latency can be monitored.

**Step 4: Name and Create the Alarms**

Use the following naming convention:

- `FCAJ-Lambda-Writer-Errors-Alarm`
- `FCAJ-APIGW-5XX-ServerError-Alarm`
- `FCAJ-APIGW-Latency-High-Alarm`

Review the configuration and click **Create alarm** to complete the process. Amazon SNS can also be configured as an Alarm action when notifications through email or other notification systems are required.

#### Example: Create a Lambda Error Alarm Using AWS CLI

AWS CLI can be used to create an Alarm that monitors errors from the `DriverEventWriter` function:

```bash
aws cloudwatch put-metric-alarm \
  --alarm-name "FCAJ-Lambda-Writer-Errors-Alarm" \
  --alarm-description "Alert when DriverEventWriter fails to persist events to DynamoDB" \
  --namespace "AWS/Lambda" \
  --metric-name "Errors" \
  --dimensions Name=FunctionName,Value=DriverEventWriter \
  --statistic Sum \
  --period 60 \
  --evaluation-periods 1 \
  --threshold 1 \
  --comparison-operator GreaterThanOrEqualToThreshold \
  --treat-missing-data notBreaching \
  --region ap-southeast-1
```

This command creates an Alarm with a 60-second evaluation period. When the total number of errors from `DriverEventWriter` reaches or exceeds one during an evaluation period, the Alarm transitions to the `ALARM` state.

---

## 4. Deployment Results and Role in the FCAJ Architecture

After completing the Amazon API Gateway and Amazon CloudWatch configurations, the system has an HTTPS communication layer and a monitoring mechanism for its Serverless components.

**Deployment Results:**

- Successfully created the `fcaj-driver-monitoring-api` HTTP API in the `ap-southeast-1` Region.
- Configured the `POST /events` Route and integrated it with the `DriverEventWriter` Lambda function.
- Configured the `GET /events` Route and integrated it with the `DriverEventReader` Lambda function.
- Used the `$default` Stage with Auto-deploy enabled.
- Configured CORS to allow the CloudFront frontend and local development environment to access the API using the specified origins, methods, and headers.
- Inspected the CloudWatch Log Groups of both Lambda functions.
- Defined three CloudWatch Alarms to monitor Lambda Errors, API Gateway 5xx errors, and API Gateway Latency.

**Role of Each Service in the FCAJ Processing Flow:**

| Component | Responsibility |
|---|---|
| Amazon API Gateway | Receives HTTP requests from the Edge device and React Dashboard |
| `POST /events` | Forwards event data to `DriverEventWriter` |
| `GET /events` | Forwards data retrieval requests to `DriverEventReader` |
| Amazon CloudWatch Logs | Stores Lambda execution logs and error information |
| Amazon CloudWatch Alarms | Detects monitored metrics that exceed configured thresholds |

**Overall Processing Flow:**

1. The Edge device detects abnormal driving behavior and generates a monitoring event.
2. The event data is sent over HTTPS to API Gateway through `POST /events`.
3. API Gateway forwards the request to `DriverEventWriter`.
4. The Writer function stores the event in DynamoDB.
5. The React Dashboard calls `GET /events` to retrieve event history.
6. API Gateway forwards the request to `DriverEventReader`.
7. The Reader function retrieves data from DynamoDB and returns JSON to the frontend.
8. CloudWatch records execution logs and monitors operational metrics across the system.

**Conclusion:** Implementing Amazon API Gateway and Amazon CloudWatch completes the communication and monitoring layers of the FCAJ Serverless architecture. API Gateway connects the Edge device, Lambda functions, and React Dashboard through HTTPS endpoints. CloudWatch provides logs and alarms to support system monitoring, issue detection, and operational troubleshooting.
