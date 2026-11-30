---
title: "Flow 2 - Deploying 6 AWS Cloud Services"
date: 2026-11-29
weight: 4
chapter: false
pre: "<b> 5.4. </b>"
---
## 1. AWS Cloud Architecture Overview

After **Flow 1 (Local Edge AI)** completes webcam analysis, the system can detect behaviors such as drowsiness, yawning, head turning, and distraction, then immediately issue Vietnamese voice alerts on the local computer. These events are packaged into lightweight JSON records and synchronized with AWS Cloud.

An important design principle of this project is that **webcam images and raw video are never uploaded to the Cloud**. All image processing and facial analysis take place locally at the Edge. AWS only receives the necessary event metadata, such as driver ID, alert type, timestamp, synchronization status, and relevant detection metrics.

Flow 2 is deployed in the **Asia Pacific (Singapore) – `ap-southeast-1`** region. The architecture follows an **Event-Driven Serverless** model and combines six core AWS services to receive, process, store, monitor, and distribute the application.

The architecture aims to provide:

- **Scalability:** Automatically handles increases in event volume and application traffic.
- **Availability:** Uses managed AWS services to reduce infrastructure maintenance.
- **Security:** Applies IAM access controls and HTTPS/TLS to protect data in transit.
- **Cost Optimization:** Uses pay-as-you-go services based on actual consumption.
- **Privacy by Design:** Synchronizes event metadata only, without uploading webcam frames or video.

## 2. Six AWS Services Used in the Project

| No. | AWS Service | Actual Deployment Resource | Role in the FCAJ Architecture |
|---|---|---|---|
| **1** | **Amazon DynamoDB** | `DriverMonitoringEvents` table | Stores driver monitoring event history using `driver_id` as the Partition Key and `timestamp` as the Sort Key. |
| **2** | **AWS Lambda + IAM** | `DriverEventWriter` and `DriverEventReader` (Python 3.12) | Handles serverless business logic, including input validation, event creation, and event history queries. IAM Execution Roles grant the required permissions to Lambda. |
| **3** | **Amazon API Gateway** | `fcaj-driver-monitoring-api` HTTP API (`o0ffwvi2v5`) | Provides HTTPS endpoints such as `POST /events` and `GET /events`, connecting the Edge/Web application to Lambda. |
| **4** | **Amazon CloudWatch** | Lambda Log Groups and CloudWatch Alarms | Collects execution logs and monitors invocations, latency, Lambda errors, and API operational metrics. |
| **5** | **Amazon S3** | `fcaj-driver-monitoring-phuong2026` bucket | Stores the static production build of the React application (`dist/`) and required frontend assets. |
| **6** | **Amazon CloudFront** | Distribution `E1KN2MX5SSCDN2` – `di8pw2yp8likv.cloudfront.net` | Distributes the frontend through a CDN and provides HTTPS for browser features such as Webcam and Web Audio. |

In addition to these six services, **AWS IAM** is used throughout the architecture to manage identities and access permissions. Although IAM is not a separate data-processing component in the workflow, it is essential for securing AWS resources.

## 3. Overall Data Flow Between Edge and AWS Cloud

Data is transmitted from the driver's computer to AWS through the following sequence:

1. **Local Edge AI:** The webcam captures images, and AI models process them locally. When abnormal behavior is detected, the system immediately plays an audio alert at the Edge.
2. **Event Generation:** The system creates a JSON event record containing relevant metadata, without including raw images or video.
3. **API Gateway:** The application sends the event to the `POST /events` endpoint through an HTTPS connection.
4. **AWS Lambda:** API Gateway forwards the request to `DriverEventWriter`. Lambda validates the input and writes the event to DynamoDB.
5. **Amazon DynamoDB:** Events are stored for future monitoring history queries. When users need to view historical data, the application calls `GET /events`, which is handled by `DriverEventReader`.
6. **CloudWatch:** Logs and operational metrics are collected to support troubleshooting, performance monitoring, and incident detection.
7. **S3 and CloudFront:** The built React application is uploaded to S3, while CloudFront distributes the frontend to users over HTTPS.

## 4. AWS Deployment Sequence

To minimize resource dependency issues, the project follows a **Bottom-Up deployment approach**, starting with data storage, followed by business logic, API communication, monitoring, and finally frontend distribution.

### 4.1. Amazon DynamoDB – Creating the Event Storage Table

**[5.4.1. Amazon DynamoDB – Creating the `DriverMonitoringEvents` Table](5.4.1-create-iam-role/)**

First, create the `DriverMonitoringEvents` table in Amazon DynamoDB in the `ap-southeast-1` region.

The table uses a composite primary key design:

- **Partition Key:** `driver_id` – identifies each driver's records.
- **Sort Key:** `timestamp` – identifies when an event occurred and supports chronological history queries.
- **Capacity Mode:** On-Demand – automatically adjusts to read and write demand without requiring predefined capacity.

After creating the table, insert sample records and verify that the data can be retrieved. This is the central storage layer used by the Lambda functions in the following stages.

### 4.2. AWS Lambda and IAM – Building the Business Logic Layer

**[5.4.2. AWS Lambda & IAM – Creating `DriverEventWriter` and `DriverEventReader`](5.4.2-create-s3-gateway-endpoint/)**

After DynamoDB is ready, deploy two AWS Lambda functions using **Python 3.12** and the `boto3` library:

- **`DriverEventWriter`:** Receives data from API Gateway, validates required fields, and writes events to DynamoDB.
- **`DriverEventReader`:** Queries event history by driver and supports filtering and pagination when required.

Next, configure an **IAM Execution Role** for the Lambda functions. Each role should receive only the permissions necessary to access the DynamoDB table and write logs to CloudWatch, following the **Least Privilege** principle.

After deployment, test each function with sample JSON payloads to verify that event creation and retrieval work correctly.

### 4.3. Amazon API Gateway and CloudWatch – API Integration and Monitoring

**[5.4.3. Amazon API Gateway & CloudWatch – Configuring HTTP API, CORS, and Alarms](5.4.3-test-endpoint/)**

Next, use Amazon API Gateway to create an HTTP API named `fcaj-driver-monitoring-api`. It acts as the communication entry point between the frontend application and the Lambda processing layer.

The main API endpoints are:

| Method | Endpoint | Function |
|---|---|---|
| `POST` | `/events` | Sends monitoring events from the Edge application to AWS. |
| `GET` | `/events` | Retrieves stored event history. |

Configure API Gateway integrations with the corresponding Lambda functions. Also configure **CORS** to allow approved frontend origins, including CloudFront and Localhost during development, to send requests to the API.

Once the API is operational, use CloudWatch to:

- Inspect execution logs from `DriverEventWriter` and `DriverEventReader`.
- Monitor API request volume and latency.
- Track Lambda failures through the `Errors` metric.
- Monitor HTTP errors such as `4XX` and `5XX`.
- Configure CloudWatch Alarms to help detect operational issues.

At the end of this stage, test both endpoints using tools such as Postman or Swagger to verify that data can be submitted to and retrieved from DynamoDB.

### 4.4. Amazon S3 and CloudFront – Deploying the Frontend over HTTPS

**[5.4.4. Amazon S3 & CloudFront – Hosting the Web Application and Global HTTPS Distribution](5.4.4-configure-route53/)**

Finally, deploy the frontend application to AWS.

The application is developed using **React 19 + Vite**. Before deployment, run `npm run build` to generate the `dist/` directory containing the application's static assets.

Deployment steps:

1. **Amazon S3:** Use the `fcaj-driver-monitoring-phuong2026` bucket to store the built frontend files.
2. **Amazon CloudFront:** Create or configure Distribution `E1KN2MX5SSCDN2` to distribute content from S3.
3. **HTTPS/TLS:** Use the CloudFront domain `di8pw2yp8likv.cloudfront.net` to provide an HTTPS connection for browsers.
4. **Frontend Integration:** Verify that the application loads correctly, communicates with API Gateway, and supports browser features such as Webcam and Web Audio.

After deployment, access the CloudFront URL to confirm that the frontend is available and can communicate with the AWS backend.

## 5. Expected Results

After completing all four deployment stages, Flow 2 will provide a complete Cloud architecture with the following components:

- **DynamoDB:** Stores driver monitoring event history.
- **Lambda:** Handles event creation and retrieval.
- **API Gateway:** Provides HTTPS API endpoints for the application.
- **CloudWatch:** Monitors logs, errors, and operational status.
- **S3:** Stores the built frontend application.
- **CloudFront:** Distributes the application through HTTPS.

The combination of Local Edge AI and AWS Serverless Cloud allows the system to maintain immediate local alerts even when the Internet connection is unstable, while also supporting centralized event storage and history queries when connectivity is available.

Most importantly, synchronizing event metadata instead of webcam video reduces data transfer and helps protect user privacy. This architecture provides a foundation for future expansion without requiring a complete redesign of the Edge processing workflow.
