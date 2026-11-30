---
title: "Amazon S3 & CloudFront - Static Web Hosting and HTTPS Distribution"
date: 2026-11-29
weight: 4
chapter: false
pre: "<b> 5.4.4. </b>"
---
This is the final component of **Flow 2 (AWS Serverless Cloud)**, responsible for deploying the **React 19 + Vite** monitoring dashboard to the Cloud environment.

In this step, two AWS services are combined:

- **AWS Service 5 – Amazon S3:** Stores the compiled production static assets generated in the `dist/` directory.
- **AWS Service 6 – Amazon CloudFront:** Distributes the application through a global CDN and provides HTTPS connectivity.

Combining Amazon S3 and Amazon CloudFront allows FCAJ to deploy its monitoring interface without maintaining a dedicated Web server, while providing secure browser access.

> **Why is HTTPS through CloudFront necessary?**
>
> Modern browsers such as Google Chrome and Microsoft Edge only allow webcam access through `navigator.mediaDevices.getUserMedia()` in secure contexts, such as HTTPS or `localhost`. Therefore, delivering the application through Amazon CloudFront with HTTPS allows the browser to grant camera access for real-time driver monitoring. HTTPS also helps protect data during transmission and enables Web features that require a secure context.

---

## 1. Build the Frontend Production Bundle (`React 19 + Vite`)

Before uploading the application to Amazon S3, verify the production environment configuration to ensure that the React frontend connects to the Amazon API Gateway deployed in Section `5.4.3`.

Open the `.env.production` file inside the `fcaj-driver-monitoring` directory and configure:

```env
VITE_AWS_API_BASE_URL=https://o0ffwvi2v5.execute-api.ap-southeast-1.amazonaws.com
VITE_LOCAL_API_BASE_URL=http://127.0.0.1:8000
```

Where:

- `VITE_AWS_API_BASE_URL`: The API Gateway endpoint used when the application runs in the Cloud environment.
- `VITE_LOCAL_API_BASE_URL`: The local Backend address used during development.

### Build the Application

**Step 1: Open a Terminal**

Open a terminal in the `fcaj-driver-monitoring` project directory.

**Step 2: Run the Build Command**

```bash
cd "C:\Users\MINH PHUONG\fcaj-driver-monitoring"
npm run build
```

**Step 3: Verify the `dist/` Directory**

After `npm run build` completes successfully, Vite generates a `dist/` directory containing optimized production assets.

The directory includes:

| Component | Description |
|---|---|
| `index.html` | The main HTML file and entry point of the Single Page Application (SPA) |
| `assets/` | Contains minified JavaScript and CSS bundles optimized for production |
| `audio/` | Contains Vietnamese voice alert audio files in MP3 format |

The FCAJ application uses the following audio files:

- `alert_drowsy_vi.mp3`
- `alert_distracted_vi.mp3`
- `alert_hardware_vi.mp3`
- `alert_test_vi.mp3`

Some audio assets may be embedded as **Base64 Data URLs** in the JavaScript bundle to reduce separate audio file requests. The MP3 files in the `audio/` directory should still be retained if the application references them directly.

After verifying the contents of `dist/`, the production assets are ready to be uploaded to Amazon S3.

---

## 2. AWS Service 5: Amazon S3 – Host Static Web Assets

Amazon S3 serves as the storage layer for FCAJ static web assets. The bucket created for this deployment is:

`fcaj-driver-monitoring-phuong2026`

Production files such as `index.html`, JavaScript, CSS, and audio assets are stored in this bucket so that CloudFront can retrieve and distribute them to users.

### Steps to Create the S3 Bucket

**Step 1: Access Amazon S3**

- Sign in to the **AWS Management Console**.
- Select the Region `Asia Pacific (Singapore) – ap-southeast-1`.
- Search for and open **Amazon S3**.
- Click **Create bucket**.

**Step 2: Configure the Bucket**

Set the following parameters:

| Configuration | Value |
|---|---|
| Bucket name | `fcaj-driver-monitoring-phuong2026` |
| AWS Region | `Asia Pacific (Singapore) ap-southeast-1` |
| Object Ownership | `ACLs disabled (recommended)` |
| Default encryption | `Server-side encryption with Amazon S3 managed keys (SSE-S3)` |

For a bucket accessed through CloudFront Origin Access Control (OAC), keep **Block Public Access** enabled to prevent direct public access to S3 objects.

**Step 3: Upload Production Files**

After creating the bucket:

1. Open the `fcaj-driver-monitoring-phuong2026` bucket.
2. Navigate to the **Objects** tab.
3. Click **Upload**.
4. Upload all contents inside the `dist/` directory to the bucket root.
5. Verify the uploaded objects.

The S3 object structure should look like this:

```text
fcaj-driver-monitoring-phuong2026/
├── index.html
├── assets/
│   ├── index-xxxxx.js
│   └── index-xxxxx.css
└── audio/
    ├── alert_drowsy_vi.mp3
    ├── alert_distracted_vi.mp3
    ├── alert_hardware_vi.mp3
    └── alert_test_vi.mp3
```

*Note: Filenames inside the `assets/` directory may change between builds because Vite generates hashed filenames for production assets.*

### Upload Using AWS CLI

In addition to the AWS Console, AWS CLI can synchronize the `dist/` directory with S3:

```bash
aws s3 sync dist/ s3://fcaj-driver-monitoring-phuong2026 --delete --region ap-southeast-1
```

Where:

- `dist/`: The directory containing the production bundle.
- `s3://fcaj-driver-monitoring-phuong2026`: The destination bucket.
- `--delete`: Removes objects from S3 that no longer exist in the source directory.
- `--region ap-southeast-1`: Specifies the AWS Region.

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/12-s3-static-hosting.png" alt="Production web assets stored in Amazon S3 bucket fcaj-driver-monitoring-phuong2026" style="width: 92%; max-width: 1020px; border-radius: 8px;">
  <p><em>Figure 11. Production web assets, including index.html and the assets directory, stored in the Amazon S3 bucket fcaj-driver-monitoring-phuong2026 in the ap-southeast-1 Region.</em></p>
</div>

---

## 3. AWS Service 6: Amazon CloudFront – Global HTTPS CDN Distribution (`E1KN2MX5SSCDN2`)

After uploading the production assets to Amazon S3, the next step is to configure an **Amazon CloudFront Distribution** to deliver the application over HTTPS.

CloudFront operates as a Content Delivery Network (CDN), distributing content through Edge Locations closer to users. This reduces access latency and improves frontend loading performance.

### Steps to Create a CloudFront Distribution

**Step 1: Create a Distribution**

- Open **Amazon CloudFront** in the AWS Management Console.
- Click **Create distribution**.

**Step 2: Configure the Origin**

Under **Origin**, configure:

| Configuration | Value |
|---|---|
| Origin domain | `fcaj-driver-monitoring-phuong2026.s3.ap-southeast-1.amazonaws.com` |
| Origin access | Origin Access Control (OAC) |

Use **Origin Access Control (OAC)** to allow CloudFront to securely access S3 objects without enabling public access to the bucket.

After creating the Distribution, ensure that the S3 bucket policy allows the corresponding CloudFront Distribution to access the bucket through OAC.

**Step 3: Configure Default Cache Behavior**

Under **Default cache behavior**, configure:

| Configuration | Value |
|---|---|
| Viewer protocol policy | `Redirect HTTP to HTTPS` |
| Allowed HTTP methods | `GET, HEAD, OPTIONS` |
| Cache policy | `CachingOptimized` |

With this configuration, HTTP requests from browsers are redirected to HTTPS. CloudFront also caches content to reduce direct requests to S3.

**Step 4: Configure the Default Root Object**

Under **Settings**, enter:

`index.html`

This setting allows CloudFront to return the main application page when users access the distribution domain without specifying a particular path.

**Step 5: Configure SPA Routing Using Custom Error Responses**

Because FCAJ uses a React Single Page Application (SPA), frontend routes are handled by React Router rather than existing as individual files in S3.

When users refresh an internal frontend route using `F5`, CloudFront may receive a `403 Forbidden` or `404 Not Found` response from S3 if the corresponding object does not exist.

To support client-side routing, configure **Custom error responses** in CloudFront:

| HTTP Error Code | Response Page Path | HTTP Response Code |
|---|---|---|
| `403 (Forbidden)` | `/index.html` | `200 (OK)` |
| `404 (Not Found)` | `/index.html` | `200 (OK)` |

This configuration allows CloudFront to return `index.html` when it receives a 403 or 404 response. React Router then handles the requested frontend path in the browser.

**Step 6: Complete the Distribution**

After completing the configuration:

- Review the Origin and Cache Behavior settings.
- Create the Distribution.
- Wait until the Distribution reaches the `Enabled` status and deployment is complete.

The FCAJ deployment uses the following Distribution information:

| Configuration | Value |
|---|---|
| Distribution ID | `E1KN2MX5SSCDN2` |
| Distribution Domain Name | `https://di8pw2yp8likv.cloudfront.net` |
| Origin | `fcaj-driver-monitoring-phuong2026.s3.ap-southeast-1.amazonaws.com` |

The application can be accessed at:

`https://di8pw2yp8likv.cloudfront.net`

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/13-cloudfront-distribution.png" alt="Amazon CloudFront Distribution E1KN2MX5SSCDN2 delivering the FCAJ application over HTTPS" style="width: 92%; max-width: 1020px; border-radius: 8px;">
  <p><em>Figure 12. Amazon CloudFront Distribution E1KN2MX5SSCDN2 in Enabled status, delivering the FCAJ application through the HTTPS domain di8pw2yp8likv.cloudfront.net.</em></p>
</div>

### CloudFront Cache Invalidation

Whenever a new production build is uploaded to S3, CloudFront may continue serving assets stored in its cache.

To request CloudFront to refresh the content, create a **Cache Invalidation** for all paths:

```bash
aws cloudfront create-invalidation \
  --distribution-id E1KN2MX5SSCDN2 \
  --paths "/*"
```

Where:

- `--distribution-id`: The ID of the CloudFront Distribution.
- `--paths "/*"`: Requests cache invalidation for all paths.

After the invalidation process is completed, CloudFront retrieves the required assets from S3 according to the configured cache behavior.

---

## 4. Deployment Results and Role in the FCAJ Architecture

After completing the Amazon S3 and Amazon CloudFront configurations, the React Dashboard has a cloud-based storage and distribution infrastructure.

**Deployment Results:**

- Successfully built the production bundle from the `React 19 + Vite` project.
- Created the `fcaj-driver-monitoring-phuong2026` S3 bucket in the `ap-southeast-1` Region.
- Uploaded production assets from the `dist/` directory to S3.
- Configured the CloudFront Distribution with ID `E1KN2MX5SSCDN2`.
- Used Origin Access Control (OAC) to secure S3 access through CloudFront.
- Enabled HTTP-to-HTTPS redirection.
- Configured `index.html` as the Default Root Object.
- Configured Custom Error Responses to support React SPA routing.
- Used Cache Invalidation to refresh content after deploying a new frontend version.

**Role of Each Service in FCAJ:**

| Component | Responsibility |
|---|---|
| Amazon S3 | Stores HTML, JavaScript, CSS, and static React Dashboard assets |
| Amazon CloudFront | Distributes content through a CDN and provides HTTPS |
| Origin Access Control | Controls CloudFront access to S3 |
| CloudFront Cache | Temporarily stores assets at Edge Locations to improve loading performance |
| Cache Invalidation | Refreshes CloudFront cached content after updates |

**Application Deployment and Access Flow:**

1. The developer runs `npm run build` to generate the production bundle in the `dist/` directory.
2. Production assets are uploaded to the Amazon S3 bucket `fcaj-driver-monitoring-phuong2026`.
3. Amazon CloudFront retrieves content from S3 through Origin Access Control.
4. Users access the React Dashboard through the CloudFront HTTPS domain.
5. The browser loads HTML, JavaScript, CSS, and audio assets from CloudFront.
6. The React frontend sends requests to Amazon API Gateway to retrieve monitoring data from the Cloud.
7. CloudFront Cache Invalidation is performed whenever a new frontend version needs to be distributed.

**Conclusion:** Implementing Amazon S3 and Amazon CloudFront completes the Web hosting and content distribution layer of FCAJ. S3 stores the production assets, while CloudFront provides HTTPS delivery, SPA routing support, and improved access performance. In particular, HTTPS is essential for allowing browsers to access the webcam during real-time driver monitoring.
