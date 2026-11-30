---
title: "Proposal"
date: 2026-11-29
weight: 2
chapter: false
pre: "<b> 2. </b>"
---
## FCAJ – Real-Time Driver Drowsiness and Distraction Detection System
### Hybrid Edge AI & AWS Serverless Cloud Driver Safety & Telemetry Platform

---

## 1. Executive Summary

### 1.1. Introduction
**FCAJ – Driver Drowsiness & Distraction Detection System** is proposed to transform passive vehicle dashcams into an active, privacy-preserving, real-time driver safety and cloud telemetry platform. By combining **Local Edge Artificial Intelligence (Flow 1)** with **AWS Serverless Cloud Infrastructure (Flow 2)** in the **Asia Pacific (Singapore) – `ap-southeast-1`** region, the system detects early signs of driver fatigue (prolonged eye closure and yawning) and visual distraction (head turning or tilting) from a 30 FPS webcam stream.

When a hazardous behavior exceeds safety time thresholds, the Edge application triggers an immediate native **Vietnamese Voice Alert (`< 30 ms` local latency)** to wake or refocus the driver—operating reliably even without an Internet connection. Concurrently, lightweight **JSON Event Metadata (`~220–300 bytes/event`, containing zero raw camera images or video)** is buffered locally and asynchronously synchronized to **Amazon DynamoDB** via **Amazon API Gateway** and **AWS Lambda**, powering a centralized **React 19 + Vite** Web Dashboard distributed globally over **Amazon CloudFront HTTPS**.

### 1.2. User Roles
- **Driver (Edge Device User)**: Authenticates into the system, calibrates neutral 3D head posture (`0°`), operates the real-time **Edge Monitor** with live webcam biometric tracking (`EAR`, `MAR`, `Pitch`, `Yaw`, `Roll`), receives immediate Vietnamese voice interventions, and reviews personal driving safety sessions.
- **Fleet Manager / Safety Supervisor (Cloud Dashboard User)**: Accesses the **Amazon CloudFront HTTPS Dashboard** (`Dashboard`, `Cloud Sync`, `Event History`, and `Analytics`) to monitor synchronized violation telemetry, analyze hourly/daily risk trends, filter violation categories, and export audit logs (`CSV/JSON`).

### 1.3. Functional Scope
- Driver registration, `SHA-256` credential authentication, session management, and Gmail SMTP 6-digit OTP password recovery synchronized with AWS DynamoDB.
- Real-time 30 FPS webcam capture and hybrid computer vision inference combining **Google MediaPipe Face Landmarker** (478 3D facial landmarks + 4 × 4 transformation matrix) and **PyTorch MobileNetV3-Small** (64 × 64 eye-state classification).
- Real-time extraction of **Eye Aspect Ratio (`EAR`)**, **Mouth Aspect Ratio (`MAR`)**, and **3D Head Pose (`Pitch, Yaw, Roll`)** with one-click neutral posture calibration and jaw-drop pitch compensation during yawning.
- Multi-tier native **Vietnamese Voice Alert system** (`< 30 ms` response) with instant `0 ms` cutoff when the driver's eyes reopen (`EAR >= 0.195`) and **Edge Watchdog** hardware fault detection.
- Local offline event buffering (`data/driver_events.json`) with automatic background retry synchronization (`ERR-08`) when Internet connectivity is restored.
- Serverless event ingestion (`POST /events`) and historical query APIs (`GET /events`) using **Amazon API Gateway**, **AWS Lambda (`DriverEventWriter`, `DriverEventReader`)**, and **Amazon DynamoDB (`DriverMonitoringEvents`)**.
- Interactive **Dashboard**, **Event History** (filtering, search, `CSV/JSON` export), and **Analytics** (weekly trend charts, violation distribution donut chart, and 24-hour risk profile) hosted on **Amazon S3** and **Amazon CloudFront HTTPS**.
- Centralized operational logging, metrics, and cost control using **Amazon CloudWatch** and **AWS Budgets**.

### 1.4. Proposal Scope Limitations
The 10-week phase focuses on delivering a complete, production-deployed **Hybrid Edge–Cloud Web & FastAPI platform** running on Windows/macOS/Linux Edge workstations with standard USB or integrated webcams (`720p/1080p @ 30 FPS`) and an **AWS Serverless backend** in `ap-southeast-1`. Direct CAN-bus vehicle ECU immobilization, infrared (IR) night-vision hardware fabrication, native iOS/Android mobile apps, and multi-region Active-Active DynamoDB Global Tables are reserved for future expansion phases.

---

## 2. Project Goals

### 2.1. General Objective
Design, build, and deploy the **FCAJ Hybrid Edge–Cloud Driver Drowsiness & Distraction Detection System** to prevent fatigue-related traffic accidents through sub-30ms local AI voice interventions while providing scalable, low-cost (`~$2.60/month`), privacy-preserving cloud telemetry and analytics on AWS.

### 2.2. Specific Objectives
- Achieve real-time facial landmark and eye-state inference on standard CPU/GPU laptops with per-frame latency under `25–30 ms`.
- Accurately detect **Prolonged Eye Closure** (`EAR < 0.195` for at least 1.4 s), **Yawning** (`MAR >= 0.50` for at least 0.70 s), and **Head Pose Distraction** (`|Yaw| >= 19.5°` or `|Pitch| >= 11.5°` while mouth closed for at least 3.0 s).
- Eliminate false head-down distraction alerts when a driver yawns via jaw-drop pitch compensation (`MAR >= 0.42`).
- Deliver immediate native **Vietnamese Voice Alerts** that stop instantaneously (`0 ms`) once the driver returns to a safe state.
- Guarantee **100% offline alert survivability** during network outages via `data/driver_events.json` and automatic cloud resynchronization upon reconnection.
- Enforce **Privacy-by-Design** by transmitting only compact JSON telemetry metadata (`~220–300 bytes`) instead of raw video streams to AWS.
- Deploy a 100% Serverless AWS Cloud backend (**DynamoDB, Lambda, IAM, API Gateway, S3, CloudFront, CloudWatch**) in `ap-southeast-1` with strict cost efficiency.

### 2.3. Completion Criteria

| Criteria Category | Target Deliverable |
| :--- | :--- |
| **Edge AI Flow (Flow 1)** | End-to-end 30 FPS webcam capture → `MediaPipe + MobileNetV3` inference → Temporal `DriverStateEngine` → Vietnamese voice alert (`< 30 ms`) & local JSON buffer. |
| **Cloud Sync Flow (Flow 2)** | Automatic asynchronous `POST /events` ingestion and `GET /events` retrieval (up to `5,000` records) across API Gateway, Lambda, and DynamoDB. |
| **Security & Privacy** | CloudFront HTTPS enforcement for WebRTC camera access, Least-Privilege IAM Execution Roles, `SHA-256` password hashing, and zero raw image upload to AWS. |
| **Cloud Deployment** | Live production web application on **Amazon CloudFront (`https://di8pw2yp8likv.cloudfront.net`)** backed by S3, API Gateway (`o0ffwvi2v5`), Lambda, and DynamoDB. |
| **Operations & Cost** | CloudWatch Log Groups (`/aws/lambda/DriverEventWriter`, `/aws/lambda/DriverEventReader`), CloudWatch Alarms, and AWS Budgets under `$5.00/month`. |

---

## 3. Problem Statement

### 3.1. High Latency & Bandwidth Costs of Cloud-Only Video Streaming
Streaming continuous 30 FPS video from vehicles to cloud GPU servers introduces `300–1,500 ms` network round-trip latency and consumes gigabytes of cellular bandwidth per hour. In critical micro-sleep scenarios at highway speeds, a 1-second cloud delay can be fatal. **FCAJ** solves this by executing all computer vision inference locally at the Edge (`< 30 ms`).

### 3.2. Loss of Safety Protection in Network Dead Zones
Vehicles frequently travel through tunnels, mountainous highways, or rural areas with unstable cellular coverage. Cloud-dependent AI systems fail completely when offline. **FCAJ** decouples local safety alerts from cloud connectivity, buffering events in `data/driver_events.json` and auto-syncing when connectivity returns.

### 3.3. Driver Privacy Concerns with Cloud Dashcams
Drivers strongly resist continuous uploading of raw cabin video to external cloud storage due to privacy and surveillance concerns. **FCAJ** enforces **Privacy-by-Design**: raw webcam frames never leave the Edge device's volatile RAM; only anonymous numeric metrics (`EAR`, `MAR`, `Yaw`, `Pitch`, `severity`, `timestamp`) are persisted to **Amazon DynamoDB**.

### 3.4. False Positives from Normal Driving Movements & Yawning
Simple single-frame threshold detectors trigger annoying false alarms when a driver blinks normally, glances briefly at rear-view mirrors, or opens their mouth wide to yawn (which shifts the chin downward and mimics a head-down pitch angle). **FCAJ** combines a temporal sliding-window `DriverStateEngine` (`1.4s` eye closure, `3.0s` head rotation) with jaw-drop pitch suppression during yawning.

### 3.5. High Idle Infrastructure Cost of Traditional Cloud Servers
Provisioning 24/7 Amazon EC2 GPU instances (`g4dn.xlarge` at approximately $380/month) and managed relational databases (`Amazon RDS`) for bursty driver event logs wastes budget during idle hours. **FCAJ** utilizes a **100% Serverless AWS architecture** (**API Gateway + Lambda + DynamoDB On-Demand + S3 + CloudFront**), reducing monthly cloud operating costs to approximately **`$2.60/month`**.

### 3.6. Browser WebRTC Camera & Audio Security Restrictions
Modern browsers block `navigator.mediaDevices.getUserMedia` (Webcam) on insecure `HTTP` websites. **FCAJ** delivers the React SPA through **Amazon CloudFront with SSL/TLS HTTPS**, ensuring seamless camera and Web Audio API permissions across devices.

---

## 4. Solution Architecture

**FCAJ** implements a **Dual-Flow Hybrid Edge–Cloud Architecture** separating time-critical AI inference on the **Local Edge Device (Flow 1)** from centralized event persistence, analytics, and global web distribution on **AWS Serverless Cloud (Flow 2)** in `ap-southeast-1` (Singapore).

### 4.1. Design Principles
- **Edge-First Safety Intervention**: Execute all heavy deep learning (`MediaPipe + MobileNetV3`) locally on the Edge workstation so Vietnamese voice alerts fire in `< 30 ms` with zero Internet dependency.
- **Privacy-by-Design (Metadata-Only Sync)**: Discard raw video frames immediately in RAM after feature extraction; transmit only `~220–300 bytes` of JSON metadata over HTTPS to AWS.
- **Offline Survival & Idempotent Retry**: Buffer unsynced events locally in `data/driver_events.json` during network outages and flush them automatically to AWS when back online.
- **100% Serverless Pay-As-You-Go Cloud**: Use **Amazon API Gateway (HTTP API)**, **AWS Lambda (`Python 3.12`)**, and **Amazon DynamoDB (On-Demand)** to eliminate idle server costs.
- **Least-Privilege Security & HTTPS Delivery**: Scope Lambda IAM Execution Roles strictly to `DriverMonitoringEvents` and CloudWatch Logs; serve the web application via **Amazon CloudFront HTTPS** backed by **Amazon S3**.

### 4.2. Solution Components

| Component | Role in the FCAJ System |
| :--- | :--- |
| **Edge AI Vision Engine (Flow 1)** | **Python 3.12, FastAPI, OpenCV, Google MediaPipe Face Landmarker, PyTorch MobileNetV3-Small** extracting 478 3D landmarks, classifying 64 × 64 eye crops, and computing `EAR`, `MAR`, and `3D Head Pose`. |
| **Temporal Driver State Engine (Flow 1)** | Evaluates continuous duration thresholds (`1.4s` eye closure, `0.70s` yawning, `3.0s` head distraction), applies jaw-drop compensation, and logs CSV research features + `data/driver_events.json`. |
| **Frontend Dashboard & Voice Alert UI** | **React 19 + Vite** SPA providing the live `Edge Monitor`, embedded Base64 native **Vietnamese Voice Alerts**, `Edge Watchdog`, `Dashboard`, `Event History`, and `Analytics` charts. |
| **Amazon CloudFront (AWS Service 1)** | Global CDN (`Distribution ID: E1KN2MX5SSCDN2` → `https://di8pw2yp8likv.cloudfront.net`) enforcing `Redirect HTTP to HTTPS` with Origin Access Control (OAC). |
| **Amazon S3 (AWS Service 2)** | Private object storage bucket (`fcaj-driver-monitoring-phuong2026`) hosting the compiled React production bundle (`dist/`, `index.html`, `assets/`, `audio/`). |
| **Amazon API Gateway (AWS Service 3)** | Managed HTTP API (`fcaj-driver-monitoring-api`, `ID: o0ffwvi2v5`) exposing `POST /events` and `GET /events` endpoints with CORS preflight (`OPTIONS`) support. |
| **AWS Lambda & IAM (AWS Service 4)** | Two serverless `Python 3.12` functions (`DriverEventWriter` and `DriverEventReader`) operating under least-privilege **AWS IAM Execution Roles**. |
| **Amazon DynamoDB (AWS Service 5)** | Serverless NoSQL table (`DriverMonitoringEvents`) with composite primary key (`driver_id` Partition Key, `timestamp` Sort Key) in On-Demand capacity mode. |
| **Amazon CloudWatch & Budgets (AWS Service 6)** | Collects Lambda execution logs (`/aws/lambda/DriverEventWriter`, `/aws/lambda/DriverEventReader`), tracks API latency/error metrics, triggers CloudWatch Alarms, and monitors monthly spend via **AWS Budgets**. |

### 4.3. Main Workflow Steps (Matching Architecture Diagram)
1. **Steps (1)–(3) [Flow A – Local Edge AI Capture & Inference]**: The driver's webcam captures 30 FPS frames **(1)** in the browser and sends local JPEG frames **(2)** to the FastAPI AI Server (`127.0.0.1:8000`). The server runs `MediaPipe Face Landmarker` and `MobileNetV3-Small` **(3)** to compute `EAR`, `MAR`, and `3D Head Pose (Pitch, Yaw, Roll)`.
2. **Steps (4)–(6) [Flow A – Temporal Rule Engine & Local Voice Alert]**: The `DriverStateEngine` evaluates temporal thresholds **(4)**. When drowsiness or distraction is confirmed, it returns the alert state **(5)** to trigger immediate **Vietnamese Voice Alerts (`< 30 ms`)** through the speaker **(6)** while logging local CSV features **(6a)** and writing to the offline retry buffer `data/driver_events.json` **(6b)**.
3. **Steps (7)–(10) [Flow B – Asynchronous Cloud Event Synchronization]**: The Edge metadata generator sends compact JSON violation metadata (`~220–300 bytes`) via `HTTPS POST /events` **(7)** to **Amazon API Gateway (`o0ffwvi2v5`)**, which invokes the **`DriverEventWriter` AWS Lambda** function **(8)** to validate and persist the record into the **Amazon DynamoDB `DriverMonitoringEvents`** table **(9)–(10)**.
4. **Steps (11)–(13) [Flow C – Global HTTPS Web Distribution & Auth]**: Remote users and fleet managers access `https://di8pw2yp8likv.cloudfront.net` **(11)**. **Amazon CloudFront** retrieves the static React SPA from **Amazon S3 (`fcaj-driver-monitoring-phuong2026`)** via OAC **(12)** and authenticates driver sessions with `SHA-256` hashed credentials and Gmail SMTP OTP recovery **(13)**.
5. **Steps (14)–(17) [Flow D – Cloud Telemetry Query, Analytics & Governance]**: The Dashboard, Event History, and Analytics views request `HTTPS GET /events` **(14)** through **Amazon API Gateway**, invoking the **`DriverEventReader` AWS Lambda** function **(15)** to query **Amazon DynamoDB** **(16)** and render real-time charts **(17)**, while **Amazon CloudWatch, AWS IAM, AWS CloudTrail, and AWS Budgets** govern security, logs, and cost.

### 4.4. Overall Architecture Diagram

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/fcaj-architecture-diagram.jpg" alt="Target Hybrid Edge-Cloud Architecture for FCAJ Driver Drowsiness and Distraction Detection System" style="width: 95%; max-width: 1200px; border-radius: 8px;">
  <p><em>Figure 1. Target Hybrid Edge-Cloud Architecture for the FCAJ Driver Drowsiness & Distraction Detection System.</em></p>
</div>

### 4.5. Security, Observability & Cost Control
- **HTTPS & CORS Enforcement**: Deliver the frontend strictly over **Amazon CloudFront HTTPS**; restrict **API Gateway CORS** to approved methods (`GET, POST, OPTIONS`) and headers.
- **Privacy-by-Design (`AWS-18`)**: Process all camera images exclusively in local Edge RAM; never upload raw photos or video streams to S3 or DynamoDB.
- **Least-Privilege IAM & Secret Protection**: Attach scoped IAM Execution Roles to `DriverEventWriter` and `DriverEventReader`; hash passwords with `SHA-256` and exclude local `.env` SMTP credentials via `.gitignore`.
- **CloudWatch Observability**: Stream all Lambda execution logs to `/aws/lambda/DriverEventWriter` and `/aws/lambda/DriverEventReader`; configure CloudWatch Alarms for `Lambda Errors >= 1` and `API Gateway 5XX > 0`.
- **Cost Control**: Use Serverless On-Demand pricing across all 6 AWS services and configure **AWS Budgets** alerts at `$5.00/month`.

---

## 5. Project Timeline (10 Weeks)

| Time | Focus | Core Tasks | Deliverables |
| :--- | :--- | :--- | :--- |
| **Week 1** | **Cloud Strategy & Problem Survey** | Survey driver drowsiness and distraction challenges; study AWS Global Infrastructure, IAM security, and Hybrid Edge–Cloud feasibility. | Project scope definition & cloud research direction. |
| **Week 2** | **Requirements & Architecture Design** | Define Flow 1 (Edge AI) and Flow 2 (AWS Serverless) boundaries; design the 17-step architecture diagram and DynamoDB table schema. | Finalized requirements specification & Hybrid Edge–Cloud architecture diagram. |
| **Week 3** | **AI Models & Spatial Feature Extraction** | Initialize GitHub repository (`fcaj-driver-monitoring`); integrate `MediaPipe Face Landmarker` (478 landmarks) and `PyTorch MobileNetV3-Small`; compute `EAR`, `MAR`, and `3D Head Pose`. | Validated model checkpoints (`models/`) & spatial feature modules (`src/`). |
| **Week 4** | **Temporal Driver State Engine & FastAPI** | Build `DriverStateEngine` temporal rules (`1.4s` eye closure, `0.70s` yawning, `3.0s` head distraction), jaw-drop pitch compensation, and FastAPI endpoints (`/api/v1/inference/frame`). | Working local FastAPI AI server on Port `8000` with Swagger UI. |
| **Week 5** | **React 19 Frontend & Edge Monitor UI** | Build the `React 19 + Vite` application, live `Edge Monitor` webcam overlay, biometric gauges (`EAR`, `MAR`, `Pitch/Yaw/Roll`), and one-click 3D Head Pose Calibration. | Interactive `Edge Monitor` frontend connected to FastAPI. |
| **Week 6** | **Vietnamese Voice Alerts & Offline Buffer** | Generate native Vietnamese voice `.mp3` alerts, embed Base64 audio data URLs, wire `Edge Watchdog`, and implement `data/driver_events.json` offline retry queue (`ERR-08`). | `< 30 ms` Vietnamese voice alerting & 100% offline survival buffer. |
| **Week 7** | **Amazon DynamoDB & AWS Lambda + IAM** | Provision `DriverMonitoringEvents` (`driver_id` PK, `timestamp` SK) in `ap-southeast-1`; deploy `DriverEventWriter` and `DriverEventReader` (`Python 3.12`) with Least-Privilege IAM roles. | Operational Serverless database and compute layer on AWS. |
| **Week 8** | **API Gateway, Auth & Gmail OTP Sync** | Create HTTP API `fcaj-driver-monitoring-api` (`o0ffwvi2v5`), configure `POST /events` & `GET /events` routes and CORS; implement `SHA-256` auth and Gmail SMTP 6-digit OTP recovery. | Live bidirectional event and account synchronization between Edge and AWS. |
| **Week 9** | **Amazon S3, CloudFront HTTPS & Analytics** | Build production bundle (`npm run build`), upload to S3 (`fcaj-driver-monitoring-phuong2026`), configure CloudFront HTTPS (`E1KN2MX5SSCDN2`), and complete `Dashboard`, `Event History`, & `Analytics`. | Global HTTPS web deployment at `https://di8pw2yp8likv.cloudfront.net`. |
| **Week 10** | **CloudWatch Observability, Testing & Demo** | Configure CloudWatch Log Groups & Alarms, verify AWS Pricing Calculator budget (`$2.60/month`), conduct end-to-end validation, and finalize bilingual Hugo documentation. | Production-ready FCAJ platform & completed internship report. |

---

## 6. Budget Estimation

Because all heavy 30 FPS computer vision inference executes locally on the Edge device (**Flow 1**) and **Flow 2** uses a **100% Serverless Pay-As-You-Go architecture** in **Asia Pacific (Singapore) – `ap-southeast-1`** (with zero EC2 GPU instances, zero RDS instances, and zero NAT Gateways), cloud operating costs are exceptionally low.

### 6.1. Budget Estimation Assumptions

| Parameter | Assumption |
| :--- | :--- |
| **AWS Region** | `ap-southeast-1` (Asia Pacific – Singapore) |
| **Static Web Hosting (Amazon S3)** | `5 GB` Standard storage, `1,000 PUT` requests, `10,000 GET` requests / month |
| **CDN Delivery (Amazon CloudFront)** | `10 GB` Data Transfer Out to Internet, `50,000 HTTPS` requests / month |
| **API Traffic (Amazon API Gateway)** | HTTP API (`o0ffwvi2v5`) handling `300,000` requests / month (`POST /events` & `GET /events`) |
| **Serverless Compute (AWS Lambda)** | `100,000` invocations / month, `128 MB` RAM allocated, average duration `30–100 ms` |
| **NoSQL Database (Amazon DynamoDB)** | On-Demand capacity mode: `5 GB` storage, `100,000 Write Request Units`, `300,000 Read Request Units` / month |
| **Observability (Amazon CloudWatch)** | `1 GB` ingested execution logs, `5` custom metrics, and `2` operational alarms |

### 6.2. Monthly & Annual Estimated Budget (AWS Pricing Calculator)

| # | Service Component | Estimation Basis (`ap-southeast-1`) | Monthly Cost (USD) |
| :-: | :--- | :--- | :---: |
| **1** | **Amazon S3** | `5 GB` Standard storage + `1,000 PUT` + `10,000 GET` requests for React `dist/` bundle | **$0.0525** |
| **2** | **Amazon CloudFront** | `10 GB` HTTPS CDN Data Transfer Out + `50,000` HTTPS requests (`E1KN2MX5SSCDN2`) | **$0.0500** |
| **3** | **Amazon API Gateway (HTTP API)** | `300,000` HTTP API requests on `/events` (`~70%` cheaper than legacy REST API) | **$0.3100** |
| **4** | **AWS Lambda** | `100,000` invocations at `128 MB` RAM (`DriverEventWriter` & `DriverEventReader`) | **$0.0300** |
| **5** | **Amazon DynamoDB (On-Demand)** | `5 GB` table storage + `100,000` Writes + `300,000` Reads on `DriverMonitoringEvents` | **$1.1500** |
| **6** | **Amazon CloudWatch** | `1 GB` Log ingestion (`/aws/lambda/DriverEvent*`) + custom metrics & CloudWatch Alarms | **$1.0115** |
| | **TOTAL ESTIMATED COST** | **`~$2.60 / month` (`~$31.20 / 12 months`, `$0.00` Upfront; effectively `$0.00` under AWS Free Tier)** | **~$2.60 / month** |

### 6.3. Cost Control Measures
- Configure **AWS Budgets** with automated email alerts at `50%`, `80%`, and `100%` of a `$5.00/month` threshold.
- Offload 100% of video frame processing to the local Edge device, transmitting only compact JSON metadata (`~220–300 bytes`) when an actual violation occurs.
- Use **Amazon API Gateway HTTP API** instead of REST API to reduce API invocation costs by up to 70%.
- Configure **Amazon DynamoDB On-Demand** mode and **AWS Lambda (`128 MB` RAM)** so the system costs `$0.00` during idle driving hours.
- Set CloudWatch Log Group retention policies (`14–30 days`) and follow the Section `5.6` teardown checklist when retiring test environments.

### 6.4. Pricing References
- [AWS Pricing Calculator](https://calculator.aws/)
- [Amazon S3 Pricing](https://aws.amazon.com/s3/pricing/)
- [Amazon CloudFront Pricing](https://aws.amazon.com/cloudfront/pricing/)
- [Amazon API Gateway Pricing](https://aws.amazon.com/api-gateway/pricing/)
- [AWS Lambda Pricing](https://aws.amazon.com/lambda/pricing/)
- [Amazon DynamoDB Pricing](https://aws.amazon.com/dynamodb/pricing/)
- [Amazon CloudWatch Pricing](https://aws.amazon.com/cloudwatch/pricing/)

---

## 7. Risk Assessment & Mitigation

| # | Risk Description | Impact | Probability | Severity | Mitigation & Contingency Strategy |
| :-: | :--- | :-: | :-: | :-: | :--- |
| **1** | **Internet Connection Loss During Driving (`ERR-08`)** | High | High | High | Execute AI inference and Vietnamese voice alerts 100% locally at the Edge; buffer events in `data/driver_events.json` (`synced_to_aws: false`) and auto-retry when back online. |
| **2** | **False Distraction Alerts During Yawning or Blinking** | Medium | Medium | Medium | Combine temporal sliding windows (`1.4s` eye closure, `3.0s` head rotation) with jaw-drop pitch compensation (`MAR >= 0.42`) and 1-click Head Pose Calibration. |
| **3** | **Driver Facial Privacy & Video Leakage Concerns** | Critical | Low | High | Enforce **Privacy-by-Design**: process frames only in volatile Edge RAM and synchronize strictly numeric JSON metadata (`~220–300 bytes`) over HTTPS. |
| **4** | **Browser Blocking Webcam or Audio on Cloud URL** | High | Medium | High | Distribute the frontend over **Amazon CloudFront HTTPS (`TLS 1.2/1.3`)** to satisfy browser `WebRTC` security rules; embed Vietnamese voice alerts as Base64 data URLs. |
| **5** | **Cross-Origin (CORS) or Type Serialization Failures** | Medium | Medium | Medium | Configure explicit API Gateway CORS headers (`GET, POST, OPTIONS`) and convert Python floats to `Decimal` inside `DriverEventWriter` / `DriverEventReader`. |
| **6** | **Webcam Disconnection or Local AI Server Crash (`ERR-01/04`)** | High | Low | Medium | Integrate real-time **Edge Watchdog** monitoring to detect camera/backend faults immediately and play the dedicated hardware warning voice alert. |
| **7** | **Scope Creep Beyond 10-Week Timeline** | High | Medium | High | Prioritize core Dual-Flow pipeline (`Flow 1 Edge AI` + `Flow 2 6 AWS Services`); lock demo scope early and defer non-essential vehicle hardware integrations. |

---

## 8. Conclusion & Expected Outcomes

**FCAJ – Driver Drowsiness & Distraction Detection System** demonstrates how **Local Edge Artificial Intelligence** and **AWS Serverless Cloud Infrastructure** complement each other to solve a life-critical transportation safety problem. By keeping high-frequency computer vision (`MediaPipe Face Landmarker` + `MobileNetV3-Small`) and native Vietnamese voice alerts at the Edge (`< 30 ms`) while leveraging **Amazon DynamoDB, AWS Lambda, AWS IAM, Amazon API Gateway, Amazon S3, Amazon CloudFront, and Amazon CloudWatch** for global dashboard delivery and historical telemetry, the platform achieves real-time responsiveness, offline resilience, strict privacy protection, and ultra-low operating cost (`~$2.60/month`).

Upon completing the 10-week project, the team delivers a fully functional production deployment showcasing real-time driver monitoring, Vietnamese voice intervention, offline buffering, and centralized cloud analytics on AWS.

| Deliverable Category | Target Outcome |
| :--- | :--- |
| **Product** | End-to-end web and edge application featuring live 30 FPS biometric monitoring, instant Vietnamese voice alerts, offline buffering, and centralized cloud analytics. |
| **Technical** | Hybrid integration of `FastAPI + MediaPipe + PyTorch MobileNetV3` with 6 AWS Serverless services (`DynamoDB, Lambda, IAM, API Gateway, S3, CloudFront, CloudWatch`). |
| **Operations** | Real-time Edge Watchdog, CloudWatch execution log groups and alarms, Gmail SMTP OTP recovery, and `$2.60/month` cost-optimized serverless operation. |
| **Scalability** | Stateless serverless cloud architecture ready to scale seamlessly from single-driver testing to thousands of concurrent fleet vehicles without server provisioning. |
