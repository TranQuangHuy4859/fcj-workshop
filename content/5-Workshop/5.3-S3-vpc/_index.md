---
title: "Local Edge AI Deployment"
date: 2026-11-29
weight: 3
chapter: false
pre: "<b> 5.3. </b>"
---

In Section 5.1, the **Hybrid Edge-Cloud Architecture** introduced **Flow 1 – Edge Device / Local (Steps 1 to 7)** as the core Artificial Intelligence processing component of the **FCAJ – Driver Drowsiness & Distraction Detection System**.

Instead of continuously transmitting video streams to the Cloud, which could introduce network latency, consume 4G/5G bandwidth, and expose personal images, the entire process is performed **100% locally on the Edge Device**.

This includes webcam frame capture, facial detection, eye-state classification, 3D head pose estimation, and Vietnamese voice warning generation.

---

## 1. Software Architecture & Edge Source Code Repository

The complete source code for Flow 1, together with the pretrained AI model weights, is optimized to approximately **9.15 MB** and centrally managed in the following GitHub Repository:

**GitHub Repository:** [https://github.com/miphphuong-eng/fcaj-driver-monitoring](https://github.com/miphphuong-eng/fcaj-driver-monitoring)

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/01-github-repository.png" alt="FCAJ GitHub Repository Structure" style="width: 92%; max-width: 1100px; border-radius: 8px;">
  <p><em>Figure 1 - Six core directories and the automation scripts in the FCAJ GitHub Repository.</em></p>
</div>

### Detailed Explanation of the Six Core Directories and Components

| Directory / File | Main Components | Responsibilities in Flow 1 (Flow A & Flow B Integration) |
|---|---|---|
| **`backend/`** | `app/main.py`, `app/api/inference.py`, `app/api/auth.py`, `app/api/events.py`, `app/services/driver_state_engine.py` | Local inference server using **FastAPI + Uvicorn** (`http://127.0.0.1:8000`). Manages the AI pipeline, temporal behavior analysis through `DriverStateEngine`, and event synchronization with AWS Cloud. |
| **`models/`** | `mediapipe/face_landmarker.task`, `pretrained/safedrive/mobilenet_webcam.pth` | Stores two pretrained AI models running offline on the Edge Device: **MediaPipe Face Landmarker** (478 3D landmarks) and **MobileNetV3-Small** (CNN-based eye classification using `64x64` images). |
| **`src/`** | `features/eye_aspect_ratio.py`, `features/head_pose.py`, `pipeline/eye_roi_preprocessor_v2.py` | Implements spatial feature extraction, including Eye ROI cropping, EAR, MAR, and 3D Euler angle estimation (`Pitch`, `Yaw`, `Roll`). |
| **`data/`** | `calibration/head_pose.json`, `driver_events.json`, `users.json`, `features/*.csv` | Stores driver head-pose calibration data (`0°` reference), research feature logs in CSV format (**Branch C**), and the offline event buffer (**Branch B – Local Event Buffer & Retry**). |
| **`fcaj-driver-monitoring/`** | `src/features/pages/edgeMonitor/`, `src/services/edgeInferenceApi.js`, `src/services/vietnameseVoiceData.js` | React + Vite frontend. Controls webcam capture, displays real-time monitoring information, and triggers Vietnamese voice warnings (**Branch A – Local Alert Output**). |
| **`1_INSTALL_FIRST_TIME.bat` & `2_START_ALL_LOCAL.bat`** | Batch automation scripts | Automatically initializes the Python virtual environment (`.venv`), installs dependencies, and starts both the Backend (Port 8000) and Frontend (Port 5173) with a double-click. |

---

## 2. Dual AI Processing Mechanism: MediaPipe Face Landmarker & MobileNetV3-Small

An important technical feature of FCAJ at **Step 3 (`AI Core` → `Spatial Feature Extraction`)** is the combination of **3D Geometric Landmarks** and **Deep CNN Image Classification**.

### 2.1. MediaPipe Face Landmarker (478 3D Landmarks)

MediaPipe is responsible for facial landmark detection and geometric feature extraction.

- Extracts 478 three-dimensional facial coordinates `(x, y, z)` and a `4x4 Facial Transformation Matrix`.
- Calculates **EAR (Eye Aspect Ratio)** using six landmarks around each eye:
  - Left eye: `[362, 385, 387, 263, 373, 380]`
  - Right eye: `[33, 160, 158, 133, 153, 144]`
- Calculates **MAR (Mouth Aspect Ratio)** using lip landmarks `[78, 13, 14, 308]` to measure mouth openness and identify potential yawning behavior.
- Solves the 3D rotation matrix to estimate three Euler angles:
  - **Pitch:** Head nodding or looking up and down.
  - **Yaw:** Head turning left or right.
  - **Roll:** Head tilting sideways.

### 2.2. MobileNetV3-Small (`EyeROIPreprocessorV2`)

MobileNetV3-Small complements MediaPipe by classifying the eye states using deep learning.

- Uses the eye coordinates detected by MediaPipe to crop the left and right eye regions separately (`crop_scale = 2.5`).
- Converts each eye image into a `64x64 Grayscale` image and normalizes pixel values to the range `[0, 1]`.
- Passes each eye image through the **MobileNetV3-Small** network to classify three states:
  - `Open`: Eye fully open.
  - `Half-Open`: Eye partially open.
  - `Closed`: Eye closed.
- Returns the classification probability, including `closed_prob`, to support subsequent temporal analysis.

### 2.3. Cross-Validation & Sunglasses Detection

To improve detection reliability, the system combines deep learning predictions with geometric features.

- Measures the average brightness of the eye region (`eye_luma`) relative to the face to identify potential dark sunglasses.
- Compares MobileNetV3-Small's `Closed` probability with the geometric condition `EAR < 0.195`.
- Uses these signals together to reduce false-positive eye-closure alerts, particularly in challenging lighting conditions or when the driver wears dark sunglasses.

---

## 3. Practical Deployment Steps in Section 5.3

The implementation and testing of Flow 1 are divided into two practical steps:

### 3.1. Start FastAPI Backend & AI Models (MediaPipe + MobileNetV3)

**[5.3.1. Start FastAPI Backend & AI Models](5.3.1-create-gwe/)**

This step covers:

- Starting the local AI inference server on port `8000`.
- Loading pretrained AI model weights into RAM/GPU.
- Initializing background synchronization workers.
- Checking Backend API endpoints through Swagger UI.
- Verifying that the local inference service is running correctly.

### 3.2. Webcam Detection, Voice Alerts & Offline Event Buffer

**[5.3.2. Test Webcam Detection, Voice Alerts & Offline Event Buffer](5.3.2-test-gwe/)**

This step covers:

- Connecting the webcam to the `Edge Monitor` interface.
- Testing real-time facial analysis and driver behavior detection.
- Verifying `DriverStateEngine` and its configured alert thresholds.
- Testing Vietnamese voice warnings through the computer speaker.
- Verifying offline event storage in `data/driver_events.json`.
- Checking automatic event synchronization and retry behavior when Internet connectivity is restored.

---

## 4. Conclusion

Flow 1 is the core processing component of the FCAJ Driver Drowsiness & Distraction Detection System. By combining MediaPipe Face Landmarker with MobileNetV3-Small, the system can analyze facial landmarks, classify eye states, extract spatial features, and evaluate driver behavior over time.

All critical inference and warning operations are performed locally on the Edge Device. This approach reduces network dependency, minimizes data transmission, and allows the driver monitoring process to continue even when the Internet connection is unavailable.

The two practical deployment steps in this section establish the local Backend, initialize AI models, connect the webcam, and verify immediate warning and offline event-buffer functionality before integrating with AWS Cloud.
