---
title: "Proposal"
date: 2026-11-16
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# Driver Drowsiness & Distraction Detection
## Real-Time Driver Drowsiness and Distraction Detection System Combining Edge AI and AWS Serverless

### 1. Problem Statement & Solution Overview

**Driver Drowsiness & Distraction Detection** is a monitoring system designed to detect early signs of driver drowsiness or distraction while driving using **Computer Vision** combined with **AWS Cloud** (deployed in the **`ap-southeast-1` – Singapore** Region), aiming to raise road safety awareness and reduce potential accident risks.

Instead of continuously streaming raw video to the cloud for processing, the system adopts a **Hybrid Edge AI + AWS Serverless** model with two decoupled processing flows:
* **At the Edge (Flow 1 – Edge Device / Local):** Facial images captured from the webcam (`640×480`) are processed directly on-device via **FastAPI Local Backend**, **OpenCV**, **MediaPipe Face Landmarker (478 landmarks)**, and **MobileNetV3-Small** to extract behavioral features, perform spatiotemporal state analysis, and trigger instant Vietnamese voice alerts through the device speaker. Raw video is never transmitted outside the local device.
* **On AWS Cloud (Flow 2 – AWS Serverless):** Only JSON **metadata** of detected anomaly events (`event_id`, `driver_id`, `event_type`, `severity`, `edge_intervention`, `ear`, `mar`, `timestamp`) is sent to AWS via **Amazon API Gateway (HTTP API)** and **AWS Lambda** for validation, deduplication using **Conditional `PutItem`**, storage in **Amazon DynamoDB**, and visualization on a Web Dashboard (**Amazon S3 + CloudFront OAC**) secured by **Amazon Cognito**.

---

### 2. Objectives & Scope

**Project Objectives**
* Build a computer vision pipeline at the edge to extract facial metrics including **EAR** (*Eye Aspect Ratio*), **MAR** (*Mouth Aspect Ratio*), eye-region state classification via **MobileNetV3-Small** (`Open`, `Half-Open`, `Closed`), **Head Pose** estimation (`Pitch`, `Yaw`, `Roll` calibrated over 25 frames), and experimental **Gaze Direction** tracking.
* Apply a spatiotemporal state analyzer (**`DriverStateEngine`**) based on sliding windows and rule-based logic to accurately recognize 5 driver states, minimize false alarms, and deliver 3-level local Vietnamese voice alerts.
* Deploy a lightweight, secure, and cost-optimized **AWS Serverless** backend (`$2.60/month`) to ingest, deduplicate, store, and query event history.
* Ensure stable system operation even during Internet outages through local CSV feature logging, local event buffering (**Local Event Buffer**), and automated retries (**Background Retry Worker** running every 5 seconds).

**Project Scope**
* **Edge AI Processing:** Capture frames via webcam (`640×480`), detect 478 facial landmarks, extract 34 feature metrics, and analyze states over time. The **Gaze Direction** component (utilizing iris landmarks `468–477`) is implemented in an experimental research branch and requires further evaluation before being promoted to an official detection criterion.
* **AWS Cloud Infrastructure:** Build a complete Serverless stack in the **`ap-southeast-1` (Singapore)** Region comprising **Amazon API Gateway (HTTP API)**, **AWS Lambda** (`DriverEventWriter` & `DriverEventReader`), **Amazon DynamoDB** (`DriverMonitoringEvents`), **Amazon Cognito**, **Amazon S3 (private)**, **Amazon CloudFront (OAC)**, **Amazon CloudWatch**, **AWS IAM**, **AWS CloudTrail**, and **AWS Budgets** (along with **AWS WAF** as an *Optional* extended protection component).
* **Testing & Evaluation:** Evaluate detection accuracy across varying lighting conditions and camera angles, and test data synchronization reliability during network disconnection and recovery.

---

### 3. Challenges to Address

* **Difficulty in Timely Detection of Drowsiness and Distraction:** Behavioral cues such as prolonged eye closure, continuous yawning, head posture changes, or gaze deviation occur rapidly, making it difficult for drivers to self-monitor without continuous automated tracking support.
* **Limitations of Centralized Cloud Video Processing:** Streaming real-time video to the cloud requires high network bandwidth, increases response latency in scenarios demanding instant alerts, incurs high infrastructure costs, and poses potential risks to driver visual privacy.
* **Data Loss or Duplication Under Unstable Network Conditions:** Devices operating on moving vehicles frequently experience temporary network drops. Without local buffering and unique event identification control, alert data risks being lost or recorded multiple times during retries.

---

### 4. Preliminary Solution Architecture

![Driver Drowsiness & Distraction Detection Architecture](/fcj-workshop-template/images/33.png)

#### 10-Stage System Processing Workflow

1. **Edge Data Collection:** The webcam captures real-time facial images of the driver via the browser (`WebRTC getUserMedia`, `640×480` resolution) and sends local JPEG frames (~5 FPS) to the **FastAPI Local Backend** (with a fallback mode running WebAssembly models directly in the browser). Raw video is not transmitted to AWS.
2. **Edge AI Processing:** **OpenCV**, **MediaPipe Face Landmarker (478 landmarks)**, **MobileNetV3-Small** (classifying eye-region images as `Open`, `Half-Open`, `Closed`), and **Head Pose Estimation** (25-frame neutral posture calibration) are used to extract **EAR**, **MAR**, head rotation angles (`Pitch`, `Yaw`, `Roll`), and experimental **Gaze Direction**.
3. **Spatiotemporal State Analysis (`DriverStateEngine`):** Spatial features are passed through a sliding-window, rule-based temporal analyzer to classify 5 states (`NORMAL`, `DROWSY_CANDIDATE`, `DISTRACTION_CANDIDATE`, `YAWNING_CANDIDATE`, `UNKNOWN`) using duration thresholds and hysteresis.
4. **Instant Alerting & On-Device Storage:** The system executes 3 parallel branches: playing 3-level Vietnamese voice alerts through the device speaker; logging 34 per-frame metrics to CSV for research; and storing event metadata with a unique `event_id` in the **Local Event Buffer** (`data/driver_events.json`), automatically retrying every 5 seconds via the **Background Retry Worker** during network interruptions.
5. **Sending Data to AWS:** The device sends JSON metadata payloads over **HTTPS `POST /events`** to **Amazon API Gateway (HTTP API)** in the `ap-southeast-1` Region.
6. **Event Validation and Recording:** Requests from API Gateway are routed to the **AWS Lambda (`DriverEventWriter`)** function to validate payload integrity. Lambda then executes a **Conditional `PutItem`** into the **Amazon DynamoDB (`DriverMonitoringEvents`)** table keyed on `event_id` to prevent duplicate event writes upon `retry`.
7. **Sign-In and Authentication:** The Dashboard uses **Amazon Cognito User Pool** to manage registration, sign-in, and **JWT** issuance, while **API Gateway** integrates a **JWT Authorizer** to authenticate access for each request.
8. **Querying Event History:** When users view event history on the Dashboard, the application sends **`GET /events`** through API Gateway to the **AWS Lambda (`DriverEventReader`)** function to query data from DynamoDB by `driver_id`.
9. **Displaying the Dashboard:** The static Frontend (**React + Vite**) is bundled, stored on **Amazon S3 (private)**, and delivered through **Amazon CloudFront** using **Origin Access Control (OAC)**.
10. **System Monitoring and Governance:** **Amazon CloudWatch** collects API access logs, Lambda logs, errors, duration, and DynamoDB metrics to alert on anomalies; **AWS IAM** enforces least-privilege access control; **AWS CloudTrail** logs account activity history; and **AWS Budgets** monitors operational budgets.

#### Summary of AWS Services Used

| Functional Group | AWS Services | Role in Architecture |
| --- | --- | --- |
| **API Ingestion & Compute** | Amazon API Gateway (HTTP API), AWS Lambda | Ingests `POST/GET /events` from Edge Devices and the Dashboard, validates JWT tokens, and executes write/read logic (`DriverEventWriter` & `DriverEventReader`). |
| **Data Storage** | Amazon DynamoDB | Centrally stores event metadata in the `DriverMonitoringEvents` table, enforcing uniqueness via Conditional `PutItem` on `event_id`. |
| **Frontend & Content Delivery** | Amazon S3 (private), Amazon CloudFront (OAC) | Securely hosts static React + Vite web assets and delivers the Dashboard over HTTPS. |
| **Authentication & Security** | Amazon Cognito, AWS IAM, AWS WAF *(Optional)* | Manages user authentication/JWT issuance, enforces least-privilege service permissions, and provides optional perimeter API protection. |
| **Monitoring & Cost Management** | Amazon CloudWatch, AWS CloudTrail, AWS Budgets | Collects logs, metrics, and alarms; audits account activity; and enforces operational budget thresholds. |

---

### 5. Implementation Plan & Timeline

The project execution roadmap aligns with the 11-week internship schedule (**September 21, 2026 – November 30, 2026**):

* **Phase 1 – AWS Fundamentals & Core Edge Pipeline (Weeks 1 – 8 | Sep 21, 2026 – Nov 13, 2026):**
  * Build hands-on proficiency in core AWS services (VPC, EC2, S3, DynamoDB, IAM, CloudWatch) and Serverless patterns.
  * Develop the initial Edge AI pipeline using webcam input, OpenCV, MediaPipe Face Landmarker (478 landmarks), MobileNetV3-Small (extracting EAR, MAR, Head Pose, and Gaze), and the `DriverStateEngine` spatiotemporal analyzer.
* **Phase 2 – Architecture Design & Proposal Finalization (Week 9 | Nov 16, 2026 – Nov 20, 2026):**
  * Finalize the **Driver Drowsiness & Distraction Detection** project scope using a Hybrid Edge AI + AWS Serverless approach.
  * Complete the 10-stage architecture diagram, design authentication/data flows, and estimate infrastructure costs via the AWS Pricing Calculator (`$2.60/month`).
* **Phase 3 – AWS Deployment, Edge Refinement & Testing (Week 10 | Nov 23, 2026 – Nov 27, 2026):**
  * Deploy the complete Serverless stack in AWS Region `ap-southeast-1`: DynamoDB, Cognito, Lambda (`DriverEventWriter` & `DriverEventReader`), API Gateway, S3 (private), CloudFront (OAC), CloudWatch, IAM, CloudTrail, and AWS Budgets.
  * Refine the **Local Event Buffer & Retry (5-second interval)** mechanism, tune **`DriverStateEngine`** thresholds, and evaluate the stability of the experimental **Gaze Direction** branch.
  * Conduct accuracy testing across diverse lighting conditions and camera angles, and validate offline-to-online data synchronization.
* **Phase 4 – Report Consolidation & Project Demo (Week 11 | Nov 30, 2026):**
  * Finalize project documentation on the reporting site, run a live end-to-end demo of the data flow from Edge to Cloud, and clean up AWS resources upon completion.

---

### 6. Budget & Cost Estimation

The system leverages 100% **AWS Serverless** services under a **Pay-as-you-go** pricing model in the **Asia Pacific (Singapore) (`ap-southeast-1`)** Region. Based on the **AWS Pricing Calculator** estimate:

* **Upfront Cost:** `$0.00 USD`
* **Monthly Cost:** `$2.60 USD`
* **Total First 12 Months Cost:** `$31.20 USD`

| AWS Service | Description & Estimated Configuration | Upfront (USD) | Monthly (USD) | First 12 Months (USD) |
| --- | --- | :---: | :---: | :---: |
| **Amazon CloudFront** | Web Dashboard distribution: Data transfer out to internet `5 GB/month`, Data transfer out to origin `0 GB/month`, `100,000` HTTPS requests/month. | `$0.00` | `$1.1500` | `$13.80` |
| **Amazon CloudWatch** | *Driver Detection - Monitoring and Logging*: Standard Logs ingested `1 GB`, Expected Logs scanned `1 GB`, `3` Standard Resolution Alarm Metrics, `70` mobile OTEL events/spans per visit (sampling rate `1`). | `$0.00` | `$1.0115` | `$12.14` |
| **Amazon DynamoDB** | *Driver Detection - Event Metadata Table*: On-demand capacity, `Standard` table class, `1 KB` average item size, `1 GB` data storage. | `$0.00` | `$0.3100` | `$3.72` |
| **Amazon API Gateway** | *Driver Detection - HTTP API*: `1 KB` average request size, estimated `42` requests/month, no cache enabled. | `$0.00` | `$0.0525` | `$0.63` |
| **AWS Lambda** | *Driver Detection - Event Writer and Reader*: `x86` architecture, `512 MB` ephemeral storage, `Buffered` invoke mode, `42,000` requests/month. | `$0.00` | `$0.0500` | `$0.60` |
| **Amazon S3** | *Driver Detection - React Dashboard Storage*: S3 Standard storage `1 GB/month`, `100` PUT/COPY/POST/LIST requests, `10,000` GET/SELECT requests. | `$0.00` | `$0.0300` | `$0.36` |
| **Amazon Cognito** | *Driver Detection - Dashboard Authentication*: `20` monthly active users (MAU), Advanced security features disabled. | `$0.00` | `$0.0000` | `$0.00` |
| **Total (Summary)** | **Total estimated cost from AWS Pricing Calculator** | **`$0.00`** | **`$2.60`** | **`$31.20`** |

Additionally, because AI inference executes directly on the user's existing edge hardware, no cloud GPU or EC2 compute costs are incurred. The architecture integrates **AWS Budgets** for automated spend alerts and designates **AWS WAF** as *Optional* to optimize costs during the evaluation phase.

---

### 7. Risks & Mitigation Strategies

| Potential Risk | Impact | Likelihood | Mitigation & Recovery Strategy |
| --- | --- | --- | --- |
| **Intermittent or Lost Internet Connectivity in Vehicles** | High | Medium | Fully decouple on-device AI inference so local Vietnamese voice alerts operate independently of network availability. Integrate a **Local Event Buffer** with a **Background Retry Worker** (5-second cycle) to automatically synchronize pending events once connectivity is restored. |
| **Duplicate Event Records During Retry Attempts** | Medium | Medium | Generate a unique `event_id` per event at the edge and execute a **Conditional `PutItem`** in Amazon DynamoDB via the `DriverEventWriter` Lambda function to reject duplicate writes. |
| **Detection Accuracy Degradation in Low Light or Off-Axis Camera Angles** | High | Medium | Combine multiple facial indicators (`EAR`, `MAR`, `MobileNetV3-Small` eye classification, and 25-frame calibrated `Head Pose`) within **`DriverStateEngine`** using duration and hysteresis thresholds; isolate **Gaze Direction** in an experimental branch for thorough validation prior to production adoption. |
| **Video Privacy Exposure and Cloud Access Security Risks** | High | Low | Never transmit raw video to the cloud (only JSON event metadata is sent); enforce least-privilege access via **AWS IAM**, authenticate dashboard users with **Amazon Cognito JWT**, and restrict direct S3 bucket access via **Amazon CloudFront OAC**. |
| **Unexpected Cloud Cost Overruns** | Medium | Low | Adopt a pure Serverless pay-per-use architecture (`$2.60/month` estimated via AWS Pricing Calculator), configure automated threshold alerts in **AWS Budgets**, and monitor usage via **Amazon CloudWatch**. |
