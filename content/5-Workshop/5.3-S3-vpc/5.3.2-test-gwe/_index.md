---
title: "Real-Time Webcam Inference, Voice Alerting & Offline Event Buffer"
date: 2026-11-29
weight: 2
chapter: false
pre: "<b> 5.3.2. </b>"
---
With the FastAPI AI Backend running on port `8000`, we now launch the **React Web Frontend** to test **Step 5 and Step 6 (Branch A – Local Alert Output)** as well as **Step 7 (Branch B – Local Event Buffer & Retry)** of the system architecture.

---

## 1. Operating the `FCAJ Edge Monitor` Live Interface

1. Open a second **CMD** window, navigate to the `fcaj-driver-monitoring` frontend directory, and start the Vite development server:

```cmd
cd /d "C:\Users\MINH PHUONG\fcaj-driver-monitoring"
npm run dev
```

2. Open your browser at `http://localhost:5173` (or access the global CloudFront HTTPS endpoint `https://di8pw2yp8likv.cloudfront.net`), sign in with a driver account, select **Edge Monitor** from the left sidebar, and click **Start Camera**.

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/04-edge-monitor-dashboard.png" alt="FCAJ Edge Monitor Real-Time Webcam Inference" style="width: 90%; max-width: 1200px; border-radius: 8px;">
  <p><em>Figure 4 - FCAJ Edge Monitor analyzing a live webcam stream in real time, displaying EAR, MAR, 3D Head Pose (Pitch/Yaw), Local Alert Output status, and Edge Watchdog telemetry.</em></p>
</div>

### Real-Time Biometric & Watchdog Telemetry Cards (Figure 4)

- **`Eye Aspect Ratio (EAR)` Card:** Displays the bilateral average EAR (e.g., `0.342` when the eyes are open), alongside independent left/right eye classifications from MobileNetV3-Small (`Left: 0.284 (Half-Open) | Right: 0.399 (Open)`).

- **`Mouth Aspect Ratio (MAR)` Card:** Displays the mouth-opening ratio computed from MediaPipe inner lip landmarks (e.g., `0.158` when the mouth is closed, increasing to `>= 0.50` during a yawn).

- **`Head Pose & Gaze` Card:** Displays real-time 3D Euler angles (`Pitch` for vertical head tilt and `Yaw` for horizontal head rotation, e.g., `Pitch: -1.9° | Yaw: -21.9°`, `Pose Valid`). Drivers can click **Recalibrate Head Pose** at any time to reset their neutral `0°` reference posture.

- **`Local Alert Output` Card:** Reflects the current state of the local audio engine, including `Audio Active`, `Testing Beep`, `Muted (1m)`, `Audio Blocked`, or the Vietnamese voice prompt currently playing.

- **`Edge Watchdog` & `Local Events` Panels:** Monitor backend connectivity (`API ONLINE`), optical clarity (`Lens Clarity: Clear 98%`), camera occlusion, sunglasses detection (`FA-08`), and candidate-state transitions in real time.

---

## 2. Spatiotemporal Behavior Rules (`DriverStateEngine`) & Vietnamese Voice Alerts

At **Steps 4, 5, and 6**, instead of triggering alerts based on single-frame noise, the `DriverStateEngine` evaluates sustained behavior durations across a sliding temporal window. It then plays **embedded native Vietnamese voice prompts (`.mp3` files bundled directly in the client application)** through the computer speaker.

| Driver Behavior & Candidate State | Trigger Threshold in `DriverStateEngine` | Anti-False Positive Mechanism | Local Vietnamese Voice Alert Prompt |
|---|---|---|---|
| **1. Drowsiness — Eye Closure (`DROWSY_CANDIDATE`)** | Bilateral eye closure (`EAR < 0.195`, confirmed by MobileNetV3) sustained for **≥ 1.4 seconds**. | **Instant Release on Eye Open:** The engine checks real-time `EAR` on every frame. As soon as the driver opens their eyes (`EAR >= 0.195`), the voice alert stops immediately. | 🔊 *"Cảnh báo! Bạn đang buồn ngủ, hãy tỉnh táo ngay!"* |
| **2. Drowsiness — Yawning (`YAWNING_CANDIDATE`)** | Mouth opening **`MAR >= 0.50`** sustained for **≥ 0.70 seconds**. | **Jaw-Drop Pitch Compensation & Hand-Occlusion Grace (`FA-09`):** When the mouth opens (`MAR >= 0.42`), lower-jaw movement is excluded from `Pitch` distraction calculations. Active yawns are also preserved for `1.2s` if the driver covers their mouth with a hand. | 🔊 *"Cảnh báo! Bạn đang buồn ngủ, hãy tỉnh táo ngay!"* |
| **3. Distraction — Left / Right Head Turn (`DISTRACTION_CANDIDATE`)** | Horizontal head rotation **`|Yaw| >= 19.5°`** sustained continuously for **≥ 3.0 seconds**. | **Rearview Mirror Glance Filtering (`FA-06`):** The 3-second delay allows normal rearview and side-mirror checks lasting less than 3 seconds without triggering false distraction alarms. | 🔊 *"Bạn đang mất tập trung, vui lòng nhìn thẳng phía trước."* |
| **4. Distraction — Looking Up / Down (`DISTRACTION_CANDIDATE`)** | Vertical head tilt **`|Pitch| >= 11.5°`**, while the mouth is closed (`MAR < 0.42`), sustained for **≥ 3.0 seconds**. | Distinguishes sustained phone viewing or head nodding from brief vertical glances. | 🔊 *"Bạn đang mất tập trung, vui lòng nhìn thẳng phía trước."* |
| **5. Camera Occlusion / Hardware Fault (`OCCLUDED / FAULT`)** | No face detected for **≥ 2.5 seconds**, unexpected webcam disconnection (`ERR-01`), or backend connection loss (`ERR-04`). | Automatically switches to the **In-Browser MediaPipe WASM Fail-safe Engine** and displays a critical red diagnostic banner in the UI. | 🔊 *"Cảnh báo sự cố kết nối thiết bị."* |

---

## 3. Verifying the Local Event Buffer & Offline Retry Queue (`data/driver_events.json`)

As depicted in **Step 7 (Branch B – Local Event Buffer & Retry)** and **Step 8 (HTTPS POST /events)**, whenever a violation is confirmed:

1. The local voice alert plays immediately through the computer speaker without waiting for the cloud (**Branch A**).
2. The `Event Metadata Generator` writes a compact JSON record into `data/driver_events.json` (**Branch B**) and asynchronously transmits it to **Amazon API Gateway (`POST /events`)**.

Open `C:\Users\MINH PHUONG\FCAJ_HANDOVER\data\driver_events.json` to inspect the recorded event payloads:

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/05-local-event-buffer.png" alt="Local Event Buffer driver_events.json" style="width: 90%; max-width: 1200px; border-radius: 8px;">
  <p><em>Figure 5 - Local event buffer `data/driver_events.json` storing lightweight JSON metadata (approximately 220 bytes per event) with the `"synced_to_aws": true` synchronization flag.</em></p>
</div>

### Key Architectural Guarantees Verified in Figure 5

- **Privacy-by-Design (`AWS-18` — Zero Raw Image Upload):** Each record in `driver_events.json` contains only text and numeric telemetry fields, such as `id`, `time`, `timestamp`, `driverId`, `category`, `violationType`, `severity`, `edgeIntervention`, `ear`, `mar`, `pitch`, and `yaw`. Raw webcam images and video streams never leave the Edge Device.

- **Offline Survival & Idempotent Retry (`ERR-08`):**
  - When online, events are sent to AWS API Gateway (`POST /events`) and marked as **`"synced_to_aws": true`** after successful synchronization.
  - If Internet connectivity is lost, new events are buffered locally with **`"synced_to_aws": false`**.
  - Once connectivity is restored, the backend `AWS Offline Event Retry Queue Worker` and the frontend `online` event listener attempt to send pending records to **Amazon DynamoDB** using their original event ID (`id`). This supports retry and duplicate-event protection.

---

## 4. Verification and Expected Results

After starting the frontend and enabling the webcam, verify the following:

1. The **Edge Monitor** page can access the webcam and display the live video stream.
2. The biometric cards display real-time EAR, MAR, and head-pose information.
3. The local audio engine displays its current status and plays the appropriate Vietnamese voice alert when a behavior threshold is reached.
4. The `Local Events` panel displays detected candidate-state transitions.
5. Confirmed events are recorded in `data/driver_events.json`.
6. When network connectivity is unavailable, new events remain in the local buffer and can be retried after the connection is restored.

These checks confirm that the Edge Device can perform local inference, issue immediate audio warnings, and preserve event metadata independently of temporary cloud connectivity.

---

## 5. Conclusion

The React frontend connects the webcam interface to the FastAPI AI Backend and provides real-time monitoring of the driver's condition. The `DriverStateEngine` evaluates behavior over time to reduce false alarms, while the local audio engine delivers Vietnamese voice alerts directly through the computer speaker.

The local event buffer provides an additional reliability layer by storing event metadata before synchronization with AWS. This allows the Edge system to continue detecting and recording events even when Internet connectivity is temporarily unavailable.

Together, these components complete the main local monitoring and alerting flow before the system proceeds to cloud-side event processing and synchronization.
