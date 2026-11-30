---
title: "Amazon DynamoDB - Create DriverMonitoringEvents Table"
date: 2026-11-29
weight: 1
chapter: false
pre: "<b> 5.4.1. </b>"
---
In the **FCAJ (Driver Drowsiness Monitoring System)**, Amazon DynamoDB serves as the cloud-based event persistence layer (Cloud Persistence Layer).

After the Local Edge AI system detects abnormal driving behaviors such as drowsiness, yawning, or driver distraction, the corresponding events are transmitted to the Cloud for storage and historical monitoring.

**Amazon DynamoDB** is a fully managed NoSQL database service designed for applications that require continuous data ingestion, flexible scalability, and low-latency read and write operations. In particular, its On-demand capacity mode allows the system to automatically adapt to actual traffic without requiring database server management.

Within the FCAJ architecture, the database table is named `DriverMonitoringEvents`, which stores detailed information about each driver monitoring event.

---

## 1. Table Design and Primary Key Structure

Before creating the table, it is necessary to define a data structure that enables efficient retrieval of each driver's event history.

The `DriverMonitoringEvents` table uses a **Composite Primary Key**, consisting of two components:

| Component | Attribute Name | Data Type | Purpose |
|---|---|---|---|
| Partition Key (PK) | `driver_id` | String (S) | Identifies each driver and groups events belonging to the same driver |
| Sort Key (SK) | `timestamp` | String (S) | Stores the event occurrence time and supports time-based sorting and queries |

**Design Explanation:**

- **Partition Key – `driver_id`:** Each driver is assigned a unique identifier, such as `DRV-001`. Events belonging to the same driver can be retrieved using this key.
- **Sort Key – `timestamp`:** Stores the event occurrence time in ISO 8601 UTC format, for example, `2026-03-31T14:52:10.412Z`. This format allows events to be sorted chronologically.
- **Composite Primary Key:** Combining these two attributes allows multiple events to be stored for the same driver at different timestamps.

With this design, the system can use the **Query** operation to retrieve a specific driver's event history instead of scanning the entire table. To retrieve the newest events first, the query can use `ScanIndexForward = false`.

### Steps to Create the Table Using AWS Management Console

**Step 1: Access Amazon DynamoDB**

- Sign in to the AWS Management Console.
- Switch the AWS Region to `Asia Pacific (Singapore) – ap-southeast-1`.
- Search for and open **Amazon DynamoDB**.
- In the left navigation panel, select **Tables**.
- Click **Create table** to start creating a new table.

**Step 2: Configure Table Details**

Under **Table details**, configure the following parameters:

| Configuration | Value |
|---|---|
| Table name | `DriverMonitoringEvents` |
| Partition key | `driver_id` |
| Partition key type | String |
| Sort key | `timestamp` |
| Sort key type | String |

**Step 3: Configure Table Settings**

Under **Table settings**, select **Customize settings** and configure:

- **Capacity mode:** Select `On-demand` to allow DynamoDB to automatically adjust read and write capacity based on actual traffic.
- **Encryption at rest:** Keep the default `AWS owned key` setting to encrypt data stored in the table.

On-demand capacity is suitable for FCAJ because the frequency of generated monitoring events is unpredictable. When no new events are generated, the system does not need to maintain a fixed Provisioned Read/Write Capacity.

**Step 4: Complete Table Creation**

- Review all configuration settings.
- Click **Create table**.
- Wait for AWS to complete the initialization process.
- Verify that the table status changes to `Active`.

Once the status becomes Active, the `DriverMonitoringEvents` table is ready to receive and store event data from the Cloud components of the system.

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/06-dynamodb-table-overview.png" alt="Amazon DynamoDB DriverMonitoringEvents table overview" style="width: 92%; max-width: 1020px; border-radius: 8px;">
  <p><em>Figure 1. Overview of the DriverMonitoringEvents table in Amazon DynamoDB, showing the driver_id Partition Key, timestamp Sort Key, and Active status in the ap-southeast-1 Region.</em></p>
</div>

---

## 2. Event Data Structure

After successfully creating the table, the next step is to examine the structure of the data stored in DynamoDB.

In FCAJ, Local Edge AI is responsible for processing camera images, analyzing facial features, and identifying the driver's condition. When abnormal behavior exceeds the configured detection thresholds, the system generates a monitoring event and synchronizes the corresponding data to the Cloud.

Each event is stored as an Item in DynamoDB with the following attributes:

```json
{
  "driver_id": "DRV-001",
  "timestamp": "2026-03-31T14:52:10.412Z",
  "event_id": "evt_1743432730412_a8f92c",
  "event_type": "DROWSINESS_EYE_CLOSURE",
  "severity": "CRITICAL",
  "duration_sec": 1.85,
  "confidence": 0.94,
  "ear_value": 0.142,
  "mar_value": 0.215,
  "head_yaw": -3.4,
  "head_pitch": 4.1,
  "edge_intervention": "VIETNAMESE_VOICE_ALERT_TRIGGERED",
  "source": "FCAJ_EDGE_FASTAPI_V2"
}
```

### Explanation of Event Attributes

| Attribute | Description |
|---|---|
| `driver_id` | Identifier of the driver associated with the event |
| `timestamp` | Event occurrence time in UTC format |
| `event_id` | Unique identifier of the monitoring event |
| `event_type` | Type of abnormal behavior detected |
| `severity` | Severity level of the detected event |
| `duration_sec` | Duration of the abnormal behavior in seconds |
| `confidence` | Confidence score of the detection result |
| `ear_value` | Eye Aspect Ratio used to evaluate eye closure |
| `mar_value` | Mouth Aspect Ratio used to identify yawning behavior |
| `head_yaw` | Head rotation angle along the Yaw axis |
| `head_pitch` | Head movement angle along the Pitch axis |
| `edge_intervention` | Warning action performed at the Edge layer |
| `source` | System component responsible for sending the event to the Cloud |

Storing metrics such as `ear_value`, `mar_value`, `head_yaw`, and `head_pitch` allows the system to record not only the detected event type but also the underlying measurements required for further analysis and driver behavior evaluation.

In particular, the `edge_intervention` attribute indicates which warning action was performed by the Edge device. This helps clearly distinguish the responsibilities of the two processing layers:

- **Edge Layer:** Detects abnormal driving behaviors and triggers direct audio warnings on the laptop without depending on an Internet connection.
- **Cloud Layer:** Receives and stores event history for monitoring, statistics, and further data analysis.

---

## 3. Verifying Data in DynamoDB (Explore Table Items)

After initializing the table, it is necessary to verify that monitoring events have been successfully recorded in Amazon DynamoDB.

This verification process helps confirm the data synchronization between Local Edge and AWS Cloud and ensures that the stored attributes follow the original data design.

### Steps to Verify Event Data

**Step 1: Access Explore Table Items**

- Open the `DriverMonitoringEvents` table in Amazon DynamoDB.
- In the left navigation panel, select **Explore table items**.

**Step 2: Query Event Data**

In the Explore table items interface:

- Select the `DriverMonitoringEvents` table.
- Choose the **Query** operation to retrieve records using the `driver_id` Partition Key.
- Enter the driver identifier to search for, for example, `DRV-001`.
- Click **Run** to execute the query.

The **Scan** operation can also be used to examine records across a broader portion of the table. However, for retrieving a specific driver's event history, **Query** is recommended because it takes advantage of the table's primary key design.

**Step 3: Verify Event Records**

After the query completes successfully, inspect the **Items returned** section to verify the following information:

- `driver_id` and `timestamp` are stored correctly.
- `event_type` accurately represents the detected abnormal behavior.
- `severity` reflects the event's warning level.
- Detection metrics such as `ear_value`, `mar_value`, `head_yaw`, and `head_pitch` are recorded correctly.
- `edge_intervention` indicates the warning action performed by the Edge device.

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/07-dynamodb-event-records.png" alt="Driver monitoring event records in Amazon DynamoDB" style="width: 92%; max-width: 1020px; border-radius: 8px;">
  <p><em>Figure 2. Driver monitoring event records displayed in the Explore table items interface of Amazon DynamoDB.</em></p>
</div>

---

## 4. Deployment Results and Role in the FCAJ Architecture

After completing the configuration and verification steps, the `DriverMonitoringEvents` table has been created in Amazon DynamoDB with a primary key structure designed to store monitoring events for individual drivers.

The main implementation results include:

- Successfully created the `DriverMonitoringEvents` table in the `ap-southeast-1` Region.
- Configured a Composite Primary Key consisting of `driver_id` and `timestamp`.
- Enabled On-demand capacity mode to automatically adjust read and write capacity.
- Configured encryption at rest using the AWS-owned key.
- Verified the JSON event structure and driver monitoring attributes.
- Confirmed that event records are displayed in the Explore table items interface.

**Role of DynamoDB in the FCAJ System:**

DynamoDB serves as the Cloud storage component for FCAJ monitoring events. Once received, the stored data can be consumed by downstream components to build APIs, display driver warning histories, and support driver status monitoring.

It also provides an important data foundation for subsequent deployment stages, particularly the integration of AWS Lambda for event processing and Amazon API Gateway for exposing data to the monitoring interface.

**Conclusion:** The implementation of Amazon DynamoDB completes the establishment of the Cloud data persistence layer, providing the foundation for integrating and operating the remaining Serverless services within the FCAJ architecture.
