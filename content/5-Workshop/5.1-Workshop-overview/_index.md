---
title: "System Overview & Architecture"
date: 2026-11-29
weight: 1
chapter: false
pre: "<b> 5.1. </b>"
---

Before implementing the system on the Edge Device and AWS Management Console, it is important to understand the overall architecture of the **FCAJ – Driver Drowsiness & Distraction Detection System**.

The system follows a **Hybrid Edge-Cloud Architecture**, combining local Artificial Intelligence (AI) processing on the Edge Device with AWS Serverless services in the Cloud.

The architecture is divided into two independent processing flows:

- **Flow 1 – Edge Device / Local:** Processes webcam frames, detects driver behavior, and generates immediate audio warnings directly on the local computer. This flow can continue operating without an Internet connection.
- **Flow 2 – AWS Cloud:** Receives event metadata, stores event history, authenticates users, provides the web dashboard, and monitors system activities.

This separation reduces alert latency, protects user privacy, and minimizes the amount of data transmitted to AWS.

---

## 1. Overall System Architecture

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/fcaj-architecture-diagram.jpg" alt="FCAJ Architecture Diagram" style="width: 90%; max-width: 1200px; border-radius: 8px;">
  <p><em>Figure 1 - Overall Hybrid Edge-Cloud Architecture of the Driver Drowsiness & Distraction Detection System.</em></p>
</div>

The architecture consists of two main areas: **Flow 1 – Edge Device / Local** on the left and **Flow 2 – AWS Cloud** on the right.

The numbered steps from (1) to (17) describe the complete data lifecycle, starting from webcam capture and ending with event history displayed on the Dashboard.

### 1.1. Flow A – Local AI Inference and Immediate Alerting (Steps 1–6)

This is the most important processing flow of the system. All facial analysis and driver behavior detection are performed locally without depending on AWS connectivity.

**Step 1 – Capture Frames (Webcam → Browser Camera Capture)**

The webcam captures the driver's face in real time. Raw images are processed locally and are not transmitted to AWS Cloud.

**Step 2 – JPEG Frames (Browser Camera Capture → FastAPI Local Backend)**

The browser captures video frames and converts them into JPEG images before sending them to the local Backend, which runs using FastAPI and Uvicorn.

Local API address:

`http://127.0.0.1:8000`

The Backend receives the frames and forwards them to the AI processing components.

**Step 3 – Extract Spatial Features (AI Core → Spatial Feature Extraction)**

The system combines Computer Vision and Deep Learning technologies:

- **OpenCV:** Supports image processing and Region of Interest extraction.
- **MediaPipe Face Landmarker:** Detects faces and extracts 478 3D facial landmarks.
- **MobileNetV3-Small:** Independently classifies the left and right eye states as Open, Half-Open, or Closed.

Based on the facial landmarks, the system calculates three groups of spatial features:

- **EAR (Eye Aspect Ratio):** Measures eye openness.
- **MAR (Mouth Aspect Ratio):** Measures mouth openness to identify yawning behavior.
- **Head Pose (Pitch, Yaw, Roll):** Determines the head's orientation and movement in three dimensions.

**Step 4 – Temporal Analysis (Spatial Feature Extraction → Driver State Engine)**

The extracted features are passed to the Spatiotemporal Analysis – Driver State Engine.

Instead of evaluating individual frames independently, the system uses a Sliding-Window Rule-based Temporal Engine to monitor continuous behavior and determine how long each behavior persists.

The system identifies the following states:

- `NORMAL`: The driver is behaving normally.
- `DROWSY_CANDIDATE`: Potential signs of drowsiness.
- `DISTRACTION_CANDIDATE`: Potential signs of distraction.
- `YAWNING_CANDIDATE`: Potential yawning behavior.
- `UNKNOWN`: Insufficient information to determine the driver's state.

**Step 5 – Prediction and Alert Decision (Driver State Engine → Local Alert Output)**

After analyzing the driver's behavior, the Driver State Engine returns the prediction results and alert decisions to the Edge Monitor interface.

The system evaluates configured safety thresholds, including eye-closure duration, yawning behavior, and head-turning or head-lowering duration.

**Step 6 – Warning Sound (Frontend Local Alert Output → Computer Speaker)**

When a dangerous behavior exceeds the configured threshold, the system immediately generates a Vietnamese voice warning through the computer speaker.

The current reference thresholds include:

- Continuous eye closure for at least 1.4 seconds.
- Yawning with `MAR ≥ 0.50`.
- Head turning or lowering for at least 3.0 seconds.

The warning is generated locally without waiting for an AWS Cloud response.

Two additional branches operate alongside the main inference process:

- **Branch A – Local Alert Output:** Determines alert conditions and plays warning sounds through the computer speaker.
- **Branch C – CSV Feature Logger:** Records frame-level features in local CSV files for research and driving-session evaluation.

### 1.2. Flow B – Event Metadata Synchronization to AWS (Steps 7–10)

After detecting abnormal behavior, the system generates an event record and synchronizes its metadata to AWS for centralized management.

**Step 7 – Event Metadata (Driver State Engine → Event Buffer & Retry)**

The Event Metadata Generator creates a JSON record containing event information, including:

- `event_id`: Unique event identifier.
- `driver_id`: Driver identifier.
- `event_type`: Detected behavior type.
- `timestamp`: Event occurrence time.
- `duration`: Behavior duration.
- `alert_triggered`: Alert status.
- `source_device`: Device that generated the event.

The event is placed in the Local Event Buffer & Retry component for temporary storage.

If the Internet connection is unavailable, the event remains stored locally and is automatically retried when connectivity is restored. The same `event_id` is retained to help prevent duplicate records.

**Step 8 – HTTPS POST /events (Local Event Buffer → Amazon API Gateway)**

The Edge Device sends an HTTPS POST request to Amazon API Gateway.

Endpoint:

`POST /events`

Only lightweight JSON metadata is transmitted to AWS. Webcam images and video recordings are not uploaded.

**Step 9 – POST /events (Amazon API Gateway → AWS Lambda Event Writer)**

Amazon API Gateway receives the request and routes it to the Lambda function:

`DriverEventWriter`

The function validates and processes the incoming event before storing it.

**Step 10 – Conditional PutItem (AWS Lambda → Amazon DynamoDB)**

`DriverEventWriter` performs the following operations:

- Validates incoming metadata.
- Checks event identifiers to prevent duplicate records.
- Writes event information to DynamoDB.
- Returns the processing result through API Gateway.

The event records are stored in the DynamoDB table:

`DriverMonitoringEvents`

The table uses the following key structure:

- Partition Key: `driver_id`.
- Sort Key: `timestamp`.

This structure supports event history queries by driver and event time.

### 1.3. Flow C – Dashboard Delivery and User Authentication (Steps 11–13)

Flow C provides the web management interface and user authentication through AWS services.

**Step 11 – Load Dashboard (Dashboard User → Amazon CloudFront)**

Users access the React Dashboard through Amazon CloudFront.

Current CloudFront URL:

`https://di8pw2yp8likv.cloudfront.net`

CloudFront distributes the frontend through HTTPS.

**Step 12 – Origin Access Control (CloudFront → Amazon S3)**

CloudFront retrieves static frontend assets from Amazon S3 Private Frontend Assets.

Current bucket:

`fcaj-driver-monitoring-phuong2026`

The bucket stores frontend resources, including:

- `index.html`
- JavaScript files in the `assets/` directory.
- CSS and other frontend resources.

The S3 bucket is configured as private, while CloudFront uses Origin Access Control (OAC) to access the origin.

**Step 13 – Sign In and JWT (Dashboard User ↔ Amazon Cognito)**

Amazon Cognito User Pool handles user authentication.

After successful sign-in, the system issues a JWT (JSON Web Token) to authenticate requests to protected API routes.

Cognito also supports password recovery through a six-digit OTP code according to the application's authentication configuration.

### 1.4. Flow D – Event History Queries and Analytics (Steps 14–17)

Flow D allows users to review synchronized events and monitor driver behavior over time.

**Step 14 – GET /events + JWT (React Dashboard → Amazon API Gateway)**

The Dashboard sends a GET request to retrieve event history for a specific driver.

Endpoint:

`GET /events?driver_id=<username>`

The request includes a JWT for user authentication.

**Step 15 – GET /events (Amazon API Gateway → AWS Lambda Event Reader)**

API Gateway routes the request to the Lambda function:

`DriverEventReader`

This function receives query parameters and handles data retrieval.

**Step 16 – Query by driver_id and timestamp (Lambda ↔ DynamoDB)**

`DriverEventReader` queries the `DriverMonitoringEvents` table using `driver_id`.

Time filters and timestamp sorting can be applied to retrieve the most recent events.

**Step 17 – JSON Response (Amazon API Gateway → React Dashboard)**

After a successful query, the event records are returned in JSON format through API Gateway.

The React Dashboard uses this information to display:

- Driver event history.
- Behavioral trends over time.
- Distribution of different violation types.
- Alert statistics.
- Event logs for auditing and evaluation.

### 1.5. Monitoring & Observability

In addition to the four main processing flows, the system uses Amazon CloudWatch to monitor the AWS Serverless components.

The two main Lambda Log Groups are:

**`/aws/lambda/DriverEventWriter`**

- Records POST `/events` requests received from the Edge Device.
- Tracks event processing and DynamoDB write operations.
- Monitors execution duration, memory usage, and operational status.

**`/aws/lambda/DriverEventReader`**

- Records GET `/events` requests from the Cloud Dashboard.
- Tracks data retrieval operations and identifies processing errors.
- Supports system activity auditing and monitoring.

CloudWatch helps developers detect Backend errors, monitor Lambda performance, and inspect system activities.

### 1.6. Account-Level Governance

The system also uses three AWS services for access control, auditing, and cost management.

- **AWS IAM:** Manages permissions between AWS services and applies the Least Privilege principle to Lambda Execution Roles.
- **AWS CloudTrail:** Records administrative activities and API events within the AWS account.
- **AWS Budgets:** Monitors spending and generates alerts when costs approach or exceed configured budget thresholds.

---

## 2. Technology Stack Summary

| Architecture Layer | Technologies / AWS Services | Main Responsibilities |
|---|---|---|
| Edge AI & Computer Vision | Python 3.12, OpenCV, MediaPipe Face Landmarker, MobileNetV3-Small | Facial detection, eye-state classification, EAR, MAR, and Head Pose extraction. |
| Local API & Edge Runtime | FastAPI, Uvicorn, React, Vite, Web Audio | Local AI processing, Edge Monitor interface, and audio warnings. |
| Local Storage & Buffer | CSV, JSON, Local Event Buffer & Retry | Stores research features and event metadata during network interruptions. |
| Frontend Delivery | Amazon CloudFront, Amazon S3 | Distributes the React Dashboard through HTTPS. |
| Authentication | Amazon Cognito | User authentication, JWT issuance, and password recovery. |
| API Management | Amazon API Gateway (HTTP API) | Handles POST /events and GET /events requests. |
| Serverless Compute | AWS Lambda | Processes event storage and retrieval operations. |
| Data Storage | Amazon DynamoDB | Stores event metadata and driver history. |
| Monitoring | Amazon CloudWatch | Collects logs, metrics, and system errors. |
| Governance | AWS IAM, CloudTrail, AWS Budgets | Manages permissions, auditing, and AWS costs. |

---

## 3. Cost Estimation

To evaluate the financial feasibility of the architecture, the team uses **AWS Pricing Calculator** to estimate the operating costs of the deployed AWS services.

An important architectural decision is to perform all Computer Vision and AI inference directly on the Edge Device. AWS Cloud only receives event metadata instead of continuously processing and storing video streams.

As a result, the system does not require continuously running EC2 or GPU Cloud instances for driver monitoring.

### 3.1. AWS Pricing Calculator Estimate Summary

According to the current estimate, the system is configured in the **Asia Pacific (Singapore) Region – `ap-southeast-1`**.

| Cost Item | Estimated Cost |
|---|---:|
| Upfront Cost | $0.00 |
| Monthly Cost | $2.60 |
| Total for 12 Months | $31.20 |
| Currency | USD |

### 3.2. Detailed Monthly Cost Breakdown

| AWS Service | Monthly Cost (USD) | 12-Month Cost (USD) |
|---|---:|---:|
| Amazon API Gateway | $0.0525 | $0.63 |
| AWS Lambda | $0.05 | $0.60 |
| Amazon DynamoDB On-Demand | $0.31 | $3.72 |
| Amazon S3 Standard | $0.03 | $0.36 |
| Amazon CloudFront | $1.15 | $13.80 |
| Amazon Cognito | $0.00 | $0.00 |
| Amazon CloudWatch | $1.0115 | $12.14 |
| **Total (Calculator Estimate)** | **~$2.60** | **$31.20** |

The main configurations used in the estimate include:

- **API Gateway:** HTTP API, calculated according to the configured request volume and API settings.
- **Lambda:** x86 architecture, 512 MB ephemeral storage, Buffered Invoke Mode, and approximately 42,000 requests per month according to the Calculator configuration.
- **DynamoDB:** Standard table, On-Demand capacity, and approximately 1 GB of stored data.
- **S3:** S3 Standard with approximately 1 GB of storage and configured PUT, GET, and LIST requests.
- **CloudFront:** Content distribution and HTTPS requests based on the estimated traffic.
- **Cognito:** Approximately 20 Monthly Active Users (MAUs).
- **CloudWatch:** Log collection, metrics, and system monitoring.

### 3.3. Cost Optimization Assessment

With an estimated operating cost of approximately **$2.60 per month**, the Hybrid Edge-Cloud architecture reduces the need for continuous cloud computing resources.

The main benefits include:

- No continuously running EC2 or GPU Cloud instances are required for webcam-based AI inference.
- Raw images and video are not transmitted to AWS, reducing data transfer requirements.
- Serverless services handle event ingestion and retrieval without requiring developers to manage Backend servers.
- The architecture can support changes in user and event volumes without manually managing server infrastructure.
- AWS Budgets can be used to monitor and control spending.

**Note:** The figures above are estimates based on the configurations and usage assumptions entered into AWS Pricing Calculator. They are not fixed prices or guaranteed free-tier costs. Actual charges may vary depending on traffic, storage consumption, log volume, AWS Region, applicable taxes, and Free Tier eligibility.

---

## 4. Conclusion

The project combines local AI processing with AWS Serverless services to build a driver monitoring system that can continue operating even when the Internet connection is unstable.

The **Edge AI flow** handles webcam processing, driver drowsiness and distraction detection, and immediate audio warnings directly on the local computer. Meanwhile, the **AWS Cloud flow** manages event metadata synchronization, event history storage, user authentication, Dashboard delivery, and system monitoring.

Separating these two processing flows reduces the system's dependency on Cloud connectivity for critical alerts while maintaining centralized event management and analysis.

This architecture provides a foundation for implementing, testing, and expanding the Driver Drowsiness & Distraction Detection System in subsequent development stages.
