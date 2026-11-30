
---
title: "Clean up resources"
date: 2026-11-29
weight: 6
chapter: false
pre: "<b> 5.6. </b>"
---

Once you have completed the deployment, testing, and final evaluation of the **FCAJ – Driver Drowsiness & Distraction Detection System**, follow the teardown sequence below if you no longer need the live cloud environment. This helps prevent unnecessary storage and operational charges on your AWS account.

{{% notice warning %}}
**Important Note Before Deleting:**

If your internship report or workshop submission is currently under review by instructors or evaluators, **DO NOT delete these resources yet** so reviewers can access the live demo at:

- **CloudFront:** https://di8pw2yp8likv.cloudfront.net
- **API Gateway:** https://o0ffwvi2v5.execute-api.ap-southeast-1.amazonaws.com

Since the AWS services in this architecture use **Serverless On-Demand / Free Tier** pricing, idle costs may be very low. However, charges may still occur from storage, logs, requests, or other active configurations.
{{% /notice %}}

---

## Recommended Top-Down Teardown Sequence

To prevent resource dependency conflicts (such as attempting to delete a non-empty S3 bucket or removing an S3 origin while CloudFront is still attached), remove the resources in a **Top-Down order**:

| Step | AWS Service / Environment | Target Resource to Remove | Key Requirement |
|---|---|---|---|
| **Step 1** | **Amazon CloudFront** | Distribution `E1KN2MX5SSCDN2` | Disable first, wait until status reaches `Deployed`, then click **Delete** |
| **Step 2** | **Amazon S3** | Bucket `fcaj-driver-monitoring-phuong2026` | Empty all objects before clicking **Delete bucket** |
| **Step 3** | **Amazon API Gateway** | HTTP API `fcaj-driver-monitoring-api` (`o0ffwvi2v5`) | Deleting the HTTP API removes its `/events` routes and CORS configuration |
| **Step 4** | **AWS Lambda & IAM** | `DriverEventWriter`, `DriverEventReader` and IAM Roles | Delete both Lambda functions, then check and remove their associated Execution Roles |
| **Step 5** | **Amazon DynamoDB** | Table `DriverMonitoringEvents` | Check and delete associated CloudWatch alarms if necessary |
| **Step 6** | **Amazon CloudWatch** | Log Groups `/aws/lambda/DriverEvent*` and Alarms | Delete unused log groups and `FCAJ-*` alarms |
| **Step 7** | **Local Edge Device** | `uvicorn` (Port 8000) and `vite` (Port 5173) | Close terminal sessions to release the webcam, RAM, and CPU |

---

## 1. Disabling and Deleting the Amazon CloudFront Distribution

1. Open the **Amazon CloudFront Console** → Select Distribution **`E1KN2MX5SSCDN2`** (`di8pw2yp8likv.cloudfront.net`).
2. Click **Disable** in the top-right corner → Confirm **Disable**.
3. Wait until the deployment status shows `Deployed` and the distribution state is `Disabled`.
4. Select Distribution **`E1KN2MX5SSCDN2`** again → Click **Delete** → Confirm **Delete**.

---

## 2. Emptying and Deleting the Amazon S3 Bucket

1. Open the **Amazon S3 Console** (`ap-southeast-1`) → Select the bucket **`fcaj-driver-monitoring-phuong2026`**.
2. Click **Empty** → Type `permanently delete` → Click **Empty** to remove all compiled static assets in the `dist/` directory.
3. Return to the **Buckets** list, select **`fcaj-driver-monitoring-phuong2026`** → Click **Delete** → Enter the bucket name to confirm deletion.

Alternatively, force-remove the bucket and its contents in one command via **AWS CLI**:

```bash
aws s3 rb s3://fcaj-driver-monitoring-phuong2026 --force --region ap-southeast-1
```

---

## 3. Deleting the Amazon API Gateway HTTP API (`fcaj-driver-monitoring-api`)

1. Open the **Amazon API Gateway Console** (`ap-southeast-1`) → Select API **`fcaj-driver-monitoring-api`** (`ID: o0ffwvi2v5`).
2. Select the API → Click **Delete** → Confirm the deletion.

Equivalent **AWS CLI** command:

```bash
aws apigatewayv2 delete-api --api-id o0ffwvi2v5 --region ap-southeast-1
```

---

## 4. Deleting the AWS Lambda Functions and IAM Execution Roles

1. Open the **AWS Lambda Console** (`ap-southeast-1`) → Navigate to **Functions**.
2. Select **`DriverEventWriter`** and **`DriverEventReader`** → Click **Actions** → **Delete** → Confirm the deletion.
3. Open the **AWS IAM Console** → Navigate to **Roles**.
4. Search for the associated Lambda Execution Roles (`DriverEventWriter-role-*`, `DriverEventReader-role-*`). Check whether they are still used by other resources, then click **Delete** if they are no longer needed.

Equivalent **AWS CLI** commands:

```bash
aws lambda delete-function --function-name DriverEventWriter --region ap-southeast-1

aws lambda delete-function --function-name DriverEventReader --region ap-southeast-1
```

---

## 5. Deleting the Amazon DynamoDB `DriverMonitoringEvents` Table

1. Open the **Amazon DynamoDB Console** (`ap-southeast-1`) → Navigate to **Tables**.
2. Select **`DriverMonitoringEvents`** → Click **Delete**.
3. If the option **Delete all CloudWatch alarms for DriverMonitoringEvents** appears, check it if you want to remove the associated alarms.
4. Type `confirm` and confirm the deletion.

Equivalent **AWS CLI** command:

```bash
aws dynamodb delete-table --table-name DriverMonitoringEvents --region ap-southeast-1
```

---

## 6. Deleting Amazon CloudWatch Log Groups and Alarms

1. Open the **Amazon CloudWatch Console** (`ap-southeast-1`).

   - Go to **Logs** → **Log groups** → Select `/aws/lambda/DriverEventWriter` and `/aws/lambda/DriverEventReader` → Click **Actions** → **Delete log group(s)**.
   - Go to **Alarms** → **All alarms** → Select the `FCAJ-*` alarms → Click **Actions** → **Delete**.

Equivalent **AWS CLI** commands:

```bash
aws logs delete-log-group --log-group-name "/aws/lambda/DriverEventWriter" --region ap-southeast-1

aws logs delete-log-group --log-group-name "/aws/lambda/DriverEventReader" --region ap-southeast-1
```

---

## 7. Stopping Local Edge AI Processes on the Workstation

On your local Edge workstation, press **`Ctrl + C`** in the two Command Prompt windows running the Backend (`Port 8000`) and Frontend (`Port 5173`).

If you need to terminate the Backend process using Windows Command Prompt, run:

```cmd
taskkill /F /IM uvicorn.exe /T
```

For the Vite Frontend, press `Ctrl + C` in the Terminal running the development server to stop the process.

---

Congratulations! You have completed the entire **FCAJ – Hybrid Edge AI & AWS Serverless Driver Drowsiness and Distraction Monitoring System** workshop!
