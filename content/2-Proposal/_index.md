---
title: "Project Proposal"
date: 2026-11-16
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# Driver Drowsiness and Distraction Detection

FCAJ Internship Project Proposal

### 1. Problem Overview and Proposed Solution

Driver drowsiness and distraction may be indicated by prolonged eye closure, yawning, or turning the head away from the direction of travel. Continuous manual monitoring is impractical, while processing video entirely in the cloud increases network dependency, latency, and data transfer requirements.

Our team is developing a webcam-based system to detect signs of driver drowsiness and distraction. Computer vision and AI inference run locally on an edge device to provide immediate warnings. AWS Cloud receives event metadata, stores event history, and supports a monitoring dashboard. Raw video does not need to be uploaded to AWS for inference.

---

### 2. Objectives and Scope

* Detect signs of prolonged eye closure, yawning, and sustained head turning or tilting using facial features and temporal thresholds.
* Provide visual warnings and Vietnamese audio alerts on the edge device without waiting for a cloud connection.
* Store event metadata, synchronize it with AWS when connectivity is available, and enable event history and statistics through a React dashboard.
* Use Cognito/JWT for the cloud authentication flow according to the deployed configuration, while distinguishing it from the custom/local login mechanism still present in the source code.

The current scope focuses on one webcam monitoring session and local facial analysis. Gaze Direction is not yet an official alert criterion. The project does not claim to replace certified safety equipment or guarantee the detection of every hazardous situation.

---

### 3. Problems to Be Addressed

* Detect risk indicators over time while reducing false alerts caused by brief blinks or head movements.
* Maintain local inference and warnings during Internet outages and prevent event data loss before synchronization.
* Provide structured event records for querying, reviewing, and aggregating data on the dashboard.
* Distinguish cloud dashboard access control from the local testing mechanism and manage data access through AWS configuration.

---

### 4. Preliminary Solution Architecture

**Edge flow:** Webcam → React client → FastAPI → OpenCV + MediaPipe Face Landmarker + MobileNetV3-Small + Head Pose/Temporal Rules → Local alert → Local Event Buffer.

**Cloud flow:** Local Event Buffer → Amazon API Gateway (HTTP API) → AWS Lambda Event Writer → Amazon DynamoDB → API Gateway/Lambda Event Reader → React Dashboard. The frontend is distributed through Amazon CloudFront with Amazon S3 as its origin. The proposed architecture uses Origin Access Control (OAC) to restrict direct access to the S3 bucket.

On the edge device, MediaPipe provides facial landmarks for calculating EAR (eye aspect ratio), MAR (mouth aspect ratio), and head pose. MobileNetV3-Small analyzes eye images. The Driver State Engine combines these signals and their duration to determine the driver's state. When a risk is detected, the application plays a Vietnamese audio warning and creates an event. Data is stored locally; the source code includes a browser-side synchronization queue and a retry worker in FastAPI. Only metadata—such as event_id, driver_id, event type, timestamp, severity, EAR/MAR, and alert action—is sent to AWS.

The cloud layer uses API Gateway, Lambda, and DynamoDB to write and retrieve events. Cognito/JWT is part of the cloud authentication flow that the team has implemented; the actual authorizers and protected endpoints should be checked against the deployed configuration. CloudWatch is included for logging and operational monitoring. IAM manages resource permissions; CloudTrail and AWS Budgets serve administrative purposes, while AWS WAF is an optional additional security component. Conditional PutItem, JWT Authorizer coverage for individual endpoints, and CloudWatch alarms must be verified against the AWS configuration, as they cannot be fully confirmed from the React/FastAPI source code alone.

---

### 5. Implementation Plan and Timeline

The project schedule follows the 11-week internship period, from **September 21, 2026, to November 30, 2026**.

* **Phase 1 – AWS Foundations and Initial Edge Pipeline Development (Weeks 1–6 | September 21 – October 30, 2026)**
  * Practice core AWS services (VPC, EC2, S3, DynamoDB, IAM, and CloudWatch) and serverless architecture concepts.
  * Build the initial edge pipeline using a webcam and OpenCV. Use MediaPipe Face Landmarker (478 landmarks) to extract facial landmarks for EAR, MAR, and head pose estimation. Use MobileNetV3-Small for eye-image analysis, explore Gaze Direction, and develop the DriverStateEngine for temporal signal analysis.

* **Phase 2 – Architecture Design and Proposal Finalization (Week 7 | November 2–6, 2026)**
  * Finalize the scope of Driver Drowsiness and Distraction Detection using a hybrid Edge AI and AWS Serverless approach.
  * Complete the 10-stage architecture diagram, design the authentication and data flows, and prepare a detailed estimate with AWS Pricing Calculator (USD 2.60/month).

* **Phase 3 – AWS Cloud Deployment, Edge Refinement, and Testing (Weeks 8–9 | November 9–20, 2026)**
  * Deploy and configure AWS services in the ap-southeast-1 Region, including DynamoDB, Cognito, Lambda (DriverEventWriter and DriverEventReader), API Gateway, private S3 storage, CloudFront (OAC), CloudWatch, IAM, CloudTrail, and AWS Budgets.
  * Complete the Local Event Buffer and five-second retry mechanism, refine DriverStateEngine thresholds, and evaluate the stability of the experimental Gaze Direction component.
  * Test detection accuracy under different lighting conditions and camera angles, and verify data synchronization after Internet connectivity is restored.

* **Phase 4 – Final Documentation and Project Demonstration (Weeks 10–11 | November 23–30, 2026)**
  * Finalize the project documentation on the reporting website, demonstrate the end-to-end data flow from Edge to Cloud, and clean up AWS resources after project completion.

---

### 6. Budget and Cost Estimation

The estimate is based on AWS Pricing Calculator for the Asia Pacific (Singapore) Region and the supplied demonstration workload assumptions. These figures are estimates, not actual incurred charges.

| AWS Service | USD/month | USD/12 months |
| --- | ---: | ---: |
| Amazon API Gateway | 0.05 | 0.63 |
| AWS Lambda | 0.05 | 0.60 |
| Amazon DynamoDB | 0.31 | 3.72 |
| Amazon S3 Standard | 0.03 | 0.36 |
| Amazon CloudFront | 1.15 | 13.80 |
| Amazon Cognito | 0.00 | 0.00 |
| Amazon CloudWatch | 1.01 | 12.14 |
| **TOTAL ACCORDING TO CALCULATOR (rounded)** | **2.60** | **31.20** |

The estimated upfront cost is USD 0. Key assumptions include 42,000 Lambda invocations per month, 1 GB of DynamoDB storage, 1 GB of S3 storage, 5 GB of monthly CloudFront data transfer to the Internet, and 20 monthly active Cognito users. The sum of displayed line items may differ slightly from the calculator total because values are rounded independently. The estimate excludes taxes, edge-device costs, development expenses, and usage beyond the stated assumptions.

---

### 7. Risks and Mitigation Strategies

| Risk | Potential Impact | Mitigation Strategy |
| --- | --- | --- |
| Poor lighting, facial occlusion, glasses, or camera angle | Reduced accuracy, false alarms, or missed detections | Test under varied conditions; refine EAR/MAR thresholds and temporal rules |
| Internet outage or failed requests | Events are not immediately uploaded to the cloud | Buffer events locally and retry when connectivity returns; test restarts and duplicate submissions |
| Duplicate event records | Inaccurate statistics or duplicate history entries | Use event_id and review idempotency handling in Lambda/DynamoDB |
| Incorrect JWT/IAM configuration | Data exposure or unauthorized access | Verify Cognito/JWT Authorizer settings and IAM policies on the deployed endpoints |
| Costs exceeding the estimate | Increased demonstration budget | Monitor usage with CloudWatch, compare actual usage with Calculator assumptions, and configure appropriate budgets |
