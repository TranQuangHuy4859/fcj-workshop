---
title: "Workshop"
date: 2026-11-29
weight: 5
chapter: false
pre: "<b> 5. </b>"
---

# FCAJ – DRIVER DROWSINESS & DISTRACTION DETECTION SYSTEM

## Overview

In this hands-on workshop, you will build and deploy the **FCAJ – Real-Time Driver Drowsiness & Distraction Detection System** using a **Hybrid Edge–Cloud Architecture** that combines **Local Edge Artificial Intelligence** with **6 AWS Serverless Cloud Services** in the **Asia Pacific (Singapore) – `ap-southeast-1`** region.

The system is architected into two coordinated processing flows:

- **Flow 1 – Local Edge AI Deployment**: Captures real-time 30 FPS webcam video directly on the Edge device (Laptop/PC), extracts 478 3D facial landmarks (`EAR`, `MAR`, `3D Head Pose: Pitch, Yaw, Roll`) using **MediaPipe Face Landmarker** and classifies eye closure states using **PyTorch MobileNetV3-Small** via a local **FastAPI** server (`< 30 ms` latency). It triggers immediate native **Vietnamese Voice Alerts** and buffers violation telemetry locally in `data/driver_events.json` for 100% offline survivability.
- **Flow 2 – AWS Serverless Cloud Infrastructure**: Synchronizes lightweight JSON event metadata (`~220–300 bytes/event`, with zero raw camera video uploaded to preserve driver privacy) to the AWS Cloud using **Amazon API Gateway**, **AWS Lambda & AWS IAM**, **Amazon DynamoDB**, **Amazon CloudWatch**, **Amazon S3**, and **Amazon CloudFront HTTPS**.

---

## Content

1. [5.1. System Overview & Architecture](5.1-workshop-overview/)
2. [5.2. Prerequisites](5.2-prerequiste/)
3. [5.3. Local Edge AI Deployment](5.3-s3-vpc/)
   - [5.3.1. FastAPI AI Backend & Local REST API System](5.3-s3-vpc/5.3.1-create-gwe/)
   - [5.3.2. Real-Time Webcam Inference, Voice Alerting & Offline Event Buffer](5.3-s3-vpc/5.3.2-test-gwe/)
4. [5.4. Flow 2 - Deploying 6 AWS Cloud Services](5.4-s3-onprem/)
   - [5.4.1. Amazon DynamoDB - Create DriverMonitoringEvents Table](5.4-s3-onprem/5.4.1-prepare/)
   - [5.4.2. AWS Lambda & IAM - Create Writer/Reader Functions and Configure Permissions](5.4-s3-onprem/5.4.2-create-interface-enpoint/)
   - [5.4.3. Amazon API Gateway & CloudWatch - Configure HTTP API, CORS and Alarms](5.4-s3-onprem/5.4.3-test-endpoint/)
   - [5.4.4. Amazon S3 & CloudFront - Static Web Hosting and HTTPS Distribution](5.4-s3-onprem/5.4.4-dns-simulation/)
5. [5.5. AWS IAM Security Policies, Privacy and System Governance](5.5-policy/)
6. [5.6. Clean up resources](5.6-cleanup/)
