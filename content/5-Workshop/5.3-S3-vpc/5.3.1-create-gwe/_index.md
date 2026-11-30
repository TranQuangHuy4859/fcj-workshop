---
title: "FastAPI AI Backend & Local REST API System"
date: 2026-11-29
weight: 1
chapter: false
pre: "<b> 5.3.1. </b>"
---
In this step, we launch the **FastAPI Local Backend** on the Edge Device, corresponding to **Steps 2, 3, and 4** in the system architecture. We verify that both **MediaPipe Face Landmarker** and **MobileNetV3-Small** are successfully loaded into memory and inspect the local REST API endpoints through **FastAPI Swagger UI**.

---

## 1. Launching the Local AI Inference Server (`run_backend.bat`)

1. After completing the initial environment setup using `1_INSTALL_FIRST_TIME.bat`, open **Command Prompt (CMD)** in the project root directory and execute:

```cmd
cd /d "C:\Users\MINH PHUONG\FCAJ_HANDOVER"
run_backend.bat
```

2. The `run_backend.bat` script automatically performs the following tasks:

   - Releases TCP port `8000` if another process is already using it.
   - Configures the `PYTHONPATH` environment variable to point to the project root.
   - Starts the **Uvicorn** ASGI server using `backend.app.main:app` at `http://127.0.0.1:8000`.

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/02-fastapi-backend.png" alt="FastAPI AI Backend Startup in CMD" style="width: 90%; max-width: 1200px; border-radius: 8px;">
  <p><em>Figure 2 - CMD console confirming the successful loading of MobileNetV3-Small, MediaPipe Face Landmarker, and background synchronization workers on port 8000.</em></p>
</div>

### Automated Startup Services (`startup_event` in `backend/app/main.py`)

As shown in **Figure 2**, the backend initializes four core services during startup:

1. **`MobileNetV3-Small loaded`**: Loads the pretrained PyTorch eye-classification checkpoint from `models/pretrained/safedrive/mobilenet_webcam.pth` onto the available compute device (`CUDA GPU` or `CPU`).

2. **`MediaPipe Face Landmarker loaded`**: Initializes the 478-point 3D facial landmark detector using `models/mediapipe/face_landmarker.task`.

3. **`Cloud OTP Relay Worker started`**: Launches a background daemon thread that polls the `__fcaj_otp_queue__` partition in AWS DynamoDB every 2 seconds. It dispatches 6-digit password recovery OTP emails through Gmail SMTP (`port 587 STARTTLS` or `port 465 SSL`).

4. **`AWS Offline Event Retry Queue Worker started`**: Launches a background daemon thread (`ERR-08`) that scans `data/driver_events.json` every 5 seconds. It automatically sends unsynchronized offline events (`"synced_to_aws": false`) to **Amazon API Gateway (`POST /events`)** when Internet connectivity is restored.

---

## 2. Inspecting Local REST API Endpoints via FastAPI Swagger UI

Once the terminal displays:

```text
Uvicorn running on http://127.0.0.1:8000
```

Open a web browser and navigate to the interactive OpenAPI documentation:

`http://127.0.0.1:8000/docs`

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/03-fastapi-swagger-ui.png" alt="FastAPI Swagger UI" style="width: 90%; max-width: 1200px; border-radius: 8px;">
  <p><em>Figure 3 - FastAPI Swagger UI displaying the local REST API endpoints for Flow 1.</em></p>
</div>

As illustrated in **Figure 3**, the local backend exposes three primary API groups:

### 2.1. AI Inference Group (`/api/v1/...`)

- **`POST /api/v1/inference/frame`**
  - **Input:** A JPEG webcam frame submitted as `multipart/form-data` by the browser (**Step 2**).
  - **Processing:** Executes `analyze_frame()` through `MediaPipeService`, `EyeROIPreprocessorV2`, `MobileNetService`, and `HeadPoseService` (**Step 3**). The results are then passed to the sliding-window temporal engine through `DriverStateEngine.update()` (**Step 4**).
  - **Output (JSON):** Returns the face detection result (`face_detected`), spatial features (`ear_left`, `ear_right`, `ear`, `mar`, `sunglasses_detected`, `eye_luma`), calibrated 3D head-pose angles (`pitch_deg`, `yaw_deg`, `roll_deg`, `pose_valid`), and temporal behavior classifications:
    - `NORMAL`
    - `DROWSY_CANDIDATE`
    - `DISTRACTION_CANDIDATE`
    - `YAWNING_CANDIDATE`
    - `UNKNOWN`

    It also reports sustained behavior durations (`both_eyes_closed_s`, `yaw_deviation_s`, `pitch_deviation_s`, `high_mar_duration_s`) and execution latency (`performance.total_ms`, approximately 15–25 ms under the tested conditions).

- **`POST /api/v1/head-pose/calibration/start` and `POST /api/v1/head-pose/calibration/reset`**
  - Collects 25 valid face frames while the driver looks straight ahead.
  - Calculates the neutral reference pose (`0° Pitch`, `0° Yaw`, `0° Roll`).
  - Saves the calibration data to `data/calibration/head_pose.json`.

- **`GET /api/v1/models` and `GET /api/v1/system`**
  - Reports model checkpoint status (`loaded` or `not_loaded`).
  - Provides the PyTorch runtime version and available hardware device information.

- **`POST /api/v1/logging/session/start`, `POST /api/v1/logging/session/stop`, and `GET /api/v1/logging/session/summary`**
  - Controls **Branch C (CSV Feature Logger)**.
  - Records frame-by-frame biometric features into local CSV files under `data/features/` for offline session analysis.

### 2.2. Authentication & Profile Group (`/api/v1/auth/...`)

- **`POST /api/v1/auth/register` and `POST /api/v1/auth/login`**
  - Handles driver registration and authentication.
  - Uses `SHA-256` password hashing, duplicate Username/Email validation, and JWT session issuance.
  - Supports bidirectional synchronization with AWS DynamoDB.

- **`POST /api/v1/auth/forgot-password` and `POST /api/v1/auth/confirm-reset-password`**
  - Generates a 6-digit OTP verification code.
  - Sets the OTP validity period to 10 minutes.
  - Sends the verification code directly to the driver's Gmail inbox.

### 2.3. Driver Events Telemetry Group (`/events`)

- **`POST /events`**
  - Saves detected violation metadata into the local buffer `data/driver_events.json` (**Step 7**).
  - Forwards the JSON payload over HTTPS to **Amazon API Gateway (`POST /events`)** (**Step 8**).

- **`GET /events?driver_id=<username>&limit=5000`**
  - Retrieves driver event history from both the local buffer and AWS Lambda `DriverEventReader`.
  - Merges and deduplicates the records to return the complete event history for the authenticated driver.

---

## 3. Verification and Expected Results

After starting the backend and opening Swagger UI, verify the following:

1. The terminal confirms that both AI models have been loaded successfully.
2. Uvicorn is running at `http://127.0.0.1:8000`.
3. The Swagger UI page at `http://127.0.0.1:8000/docs` is accessible.
4. The API groups for AI Inference, Authentication & Profile, and Driver Events Telemetry are displayed.

These checks confirm that the local FastAPI backend is ready to receive webcam frames, execute AI inference, manage driver sessions, and handle event synchronization.

---

## 4. Conclusion

The FastAPI backend provides the local REST API layer connecting the frontend with the AI inference pipeline. By loading MediaPipe Face Landmarker and MobileNetV3-Small into memory, the Edge Device can process webcam frames locally without relying on a cloud inference service.

The background workers also support OTP delivery and offline event synchronization, allowing the system to maintain important functions when network connectivity is temporarily unavailable.

The next step is to connect the frontend webcam interface to these local APIs and test real-time driver monitoring and voice alerts.
