---
title: "AWS IAM Security Policies, Privacy and System Governance"
date: 2026-11-29
weight: 5
chapter: false
pre: "<b> 5.5. </b>"
---
In an AI-powered driver monitoring system that combines Edge Computing and Cloud services, protecting drivers' personal images, controlling access to databases, and managing operational costs are essential requirements.

This section summarizes the **Security Policies**, **Privacy-by-Design Principles**, and **Governance Mechanisms** applied across both **Flow 1 (Local Edge AI)** and **Flow 2 (AWS Serverless Cloud)**.

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/anh15_security.png" alt="FCAJ security policies, privacy protection and AWS system governance" style="width: 92%; max-width: 1020px; border-radius: 8px;">
  <p><em>Figure 13. Security, privacy protection, and governance mechanisms applied to the FCAJ system.</em></p>
</div>

---

## 1. Least-Privilege Access Control with AWS IAM

Instead of granting full account-level permissions through `AdministratorAccess`, each **AWS Lambda** function (`DriverEventWriter` and `DriverEventReader`) and the **Amazon S3 Bucket** follow the **Principle of Least Privilege**.

| AWS Component | Applied Policy | Resource Scope | Security Purpose |
|---|---|---|---|
| **`DriverEventWriter` Lambda** | `dynamodb:PutItem`, `dynamodb:UpdateItem` | `arn:aws:dynamodb:ap-southeast-1:*:table/DriverMonitoringEvents` | Allows the function to write event records to the designated `DriverMonitoringEvents` table |
| **`DriverEventReader` Lambda** | `dynamodb:Query`, `dynamodb:Scan`, `dynamodb:GetItem` | `arn:aws:dynamodb:ap-southeast-1:*:table/DriverMonitoringEvents` | Allows the function to retrieve data for the Web Dashboard without granting table deletion permissions |
| **CloudWatch Logging** | `logs:CreateLogGroup`, `logs:CreateLogStream`, `logs:PutLogEvents` | `arn:aws:logs:ap-southeast-1:*:*` | Allows Lambda functions to write execution logs to CloudWatch Logs |
| **Amazon S3 Bucket Policy** | `s3:GetObject` through CloudFront Origin Access Control (OAC) | `arn:aws:s3:::fcaj-driver-monitoring-phuong2026/*` | Allows CloudFront to retrieve static Web assets while preventing unauthorized direct write or delete access |

### IAM Inline Policy Configuration (JSON)

The following JSON illustrates the DynamoDB and CloudWatch Logs permissions required by the Lambda execution role:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "LeastPrivilegeDynamoDBAccess",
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
      "Sid": "LeastPrivilegeCloudWatchLogs",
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

In the actual deployment, permissions should be separated between `DriverEventWriter` and `DriverEventReader` so that each function receives only the actions it requires. The S3 bucket policy for CloudFront OAC is configured separately from the Lambda execution role.

---

## 2. Privacy-by-Design Security Policy

A key difference between the **FCAJ Hybrid Edge–Cloud Architecture** and traditional camera surveillance systems is its focus on the **Privacy-by-Design** principle.

The system minimizes the amount of personal data transferred to the Cloud by processing camera frames locally and synchronizing only the metadata required for monitoring.

The following policies are applied:

1. **No original images or videos are uploaded to the Cloud**

   All webcam frames (`30 FPS`) are processed temporarily in the laptop's RAM using `MediaPipe Face Landmarker` and `MobileNetV3-Small`. The original frames are not transmitted to AWS and are released from memory after processing.

2. **Only lightweight event metadata is synchronized (`~220–300 bytes`)**

   When abnormal behavior is detected, such as drowsiness, yawning, or distraction, the system sends only numerical event metadata, including:

   - `ear`
   - `mar`
   - `head_yaw`
   - `head_pitch`
   - `severity`
   - `timestamp`

   These event records are transmitted to Amazon API Gateway through encrypted **HTTPS connections using TLS 1.2/1.3**.

3. **Account information and OTP recovery protection**

   - User passwords must not be stored as plaintext. Passwords are processed using a one-way password-hashing mechanism before storage or synchronization.
   - Sensitive configuration values, such as the Gmail SMTP application password (`SMTP_PASSWORD`), are stored in a local `.env` file.
   - The `.env` file is excluded from GitHub version control through `.gitignore` to prevent accidental exposure of credentials.

These measures reduce unnecessary personal data collection and help protect sensitive information throughout the system.

---

## 3. Traffic Protection and Cost Governance (AWS CloudTrail & AWS Budgets)

To maintain operational security and control Cloud expenses in accordance with the architecture defined in Section `5.1`, the FCAJ system applies the following governance mechanisms.

### A. Cross-Origin Access Control and HTTPS Enforcement

- **Amazon CloudFront:** Configured with `Redirect HTTP to HTTPS` to ensure that browser access is redirected to encrypted HTTPS connections.
- **Amazon API Gateway:** Configured to allow the required HTTP methods: `GET`, `POST`, and `OPTIONS`.
- **CORS Headers:** Restricted to the required request headers, including `Content-Type`, `Authorization`, and `X-Driver-Id`.

These configurations help control cross-origin requests and protect data transmitted between the browser and Cloud services.

### B. Infrastructure Activity Tracking with AWS CloudTrail

**AWS CloudTrail** records account activity and API calls made to AWS services.

Infrastructure changes, such as modifying Lambda functions, updating DynamoDB configurations, or changing S3 Bucket Policies, can be tracked through CloudTrail event history.

These records support security auditing, troubleshooting, and investigation of unexpected configuration changes.

### C. Cloud Cost Control with AWS Budgets

To prevent unexpected Cloud expenses, **AWS Budgets** is used to configure monthly cost thresholds.

For example, a budget can be configured with an alert when actual or forecasted spending exceeds **`$5.00/month`**.

Email notifications help the project team identify unusual increases in resource consumption and review AWS usage before costs become excessive.

---

## 4. Project Architecture Summary (Conclusion)

The **FCAJ – Driver Drowsiness & Distraction Detection System** combines **Local Edge AI** and **AWS Serverless Cloud** into an integrated monitoring architecture.

**At the Edge Device (Flow 1):**

- Detects driver eye conditions, mouth movements, and 3D head posture in real time.
- Provides immediate Vietnamese voice alerts with a reported response time of `< 30 ms`.
- Continues local detection and warning operations without an Internet connection.
- Uses the local event buffer `data/driver_events.json` to retain event records when Cloud connectivity is unavailable.

**On AWS Cloud (Flow 2):**

- Integrates six AWS service groups: **Amazon DynamoDB, AWS Lambda & IAM, Amazon API Gateway, Amazon CloudWatch, Amazon S3, and Amazon CloudFront**.
- Stores and retrieves driver monitoring events through a Serverless backend.
- Provides centralized event history and monitoring data for the Web Dashboard.
- Applies IAM access control, HTTPS communication, CloudTrail activity tracking, and AWS Budgets for security and cost governance.

**Conclusion:** By combining real-time Edge AI processing with AWS Serverless Cloud infrastructure, FCAJ provides a monitoring solution that separates local detection from centralized data management. Privacy protection, access control, operational monitoring, and cost governance are considered throughout the system architecture.
