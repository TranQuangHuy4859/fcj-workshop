---
title: "Prerequisites"
date: 2026-11-29
weight: 2
chapter: false
pre: "<b> 5.2. </b>"
---
Before deploying and testing the **FCAJ – Driver Drowsiness & Distraction Detection System**, we must prepare the development environment for both **Flow 1 (Local Edge AI)** and **Flow 2 (AWS Serverless Cloud)**. This includes verifying local runtime tools, cloning the repository, inspecting the pretrained AI model checkpoints, installing software dependencies, and preparing our AWS account in the **Asia Pacific (Singapore) – `ap-southeast-1`** region.

---

## 1. Local Edge Hardware & Software Requirements

Because the Edge application executes real-time computer vision inference locally (`< 30 ms` latency per frame) to trigger immediate Vietnamese voice alerts without sending raw video to the cloud, the Edge workstation (Laptop/PC) requires the following tools:

| Component | Required Version | Role in the FCAJ System |
|---|---|---|
| **Operating System** | Windows 10 / 11 (64-bit), macOS, or Ubuntu 22.04+ | Host environment for the local AI server and browser |
| **Webcam Hardware** | Integrated Laptop Camera or USB Webcam (`720p/1080p @ 30 FPS`) | Captures real-time driver facial video stream (`Step 1`) |
| **Python Runtime** | `Python 3.10 – 3.12` + `pip` & `venv` | Runs FastAPI, Uvicorn, OpenCV, MediaPipe, and PyTorch MobileNetV3 |
| **Node.js & npm** | `Node.js >= 18.x / 20.x LTS` | Builds and serves the `React 19 + Vite` monitoring dashboard |
| **Git Client** | `Git >= 2.40` (Git Bash / Command Prompt) | Clones the source code repository and AI model files |
| **Web Browser** | Google Chrome or Microsoft Edge | Supports WebRTC (`getUserMedia`), Web Audio API, and MediaPipe WASM |

### Verifying Installed Runtime Versions

Open **Command Prompt (CMD)** and verify that Python, Node.js, npm, and Git are properly installed on the workstation:

```cmd
python --version
node --version
npm --version
git --version
```

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/prereq-1-cmd-tools.png" alt="Verifying Python, Node.js, npm, and Git versions in CMD" style="width: 88%; max-width: 950px; border-radius: 8px;">
  <p><em>Figure 1 - Verifying installed versions of Python, Node.js, npm, and Git on the local Edge device.</em></p>
</div>

---

## 2. Cloning the Project Repository & Directory Layout

The standardized project source code (approximately **9.15 MB**) is hosted on GitHub. Open **Git Bash** or **CMD** and clone the repository to the local machine:

```bash
git clone https://github.com/miphphuong-eng/fcaj-driver-monitoring.git
cd fcaj-driver-monitoring
ls -la
```

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/prereq-2-git-clone.png" alt="Cloning the FCAJ repository and listing core directories in Git Bash" style="width: 90%; max-width: 1000px; border-radius: 8px;">
  <p><em>Figure 2 - Workspace directory structure after cloning the project repository in Git Bash.</em></p>
</div>

The workspace contains six core directories and automated launcher scripts:

- **`backend/`**: FastAPI server, `DriverStateEngine` temporal rule engine, and AWS DynamoDB synchronization bridge.
- **`models/`**: Pretrained weights for **MediaPipe Face Landmarker** and **MobileNetV3-Small**.
- **`src/`**: Spatial feature extraction modules (**EAR**, **MAR**, **3D Head Pose**, and `EyeROIPreprocessorV2`).
- **`data/`**: Neutral head-pose calibration (`calibration/head_pose.json`), user accounts (`users.json`), CSV session logs (`features/`), and the local offline event buffer (`driver_events.json`).
- **`fcaj-driver-monitoring/`**: `React 19 + Vite` frontend application and embedded Vietnamese voice alert `.mp3` assets.
- **`1_INSTALL_FIRST_TIME.bat` & `2_START_ALL_LOCAL.bat`**: Automated scripts for dependency installation and one-click local startup.

---

## 3. Verifying Pretrained Edge AI Model Checkpoints (`models/`)

Before starting the inference server, verify that both pretrained deep learning model checkpoints exist under the `models/` directory:

1. **`models/mediapipe/face_landmarker.task` (~3.6 MB):** Google MediaPipe Face Landmarker task bundle used to detect the face and extract **478 3D facial landmarks** plus the `4x4 Facial Transformation Matrix`.
2. **`models/pretrained/safedrive/mobilenet_webcam.pth` (~6.0 MB):** PyTorch **MobileNetV3-Small** checkpoint trained to classify `64x64` cropped left/right eye regions into `Open`, `Half-Open`, and `Closed` states.

Use the following command to inspect the model files on Windows:

```cmd
dir /s "C:\Users\MINH PHUONG\FCAJ_HANDOVER_final\models"
```

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/prereq-3-ai-models.png" alt="Verifying MediaPipe and MobileNetV3 model weight files in the models directory" style="width: 90%; max-width: 1000px; border-radius: 8px;">
  <p><em>Figure 3 - Inspecting the pretrained MediaPipe Face Landmarker (.task) and MobileNetV3-Small (.pth) checkpoints in the models/ directory.</em></p>
</div>

---

## 4. Installing Python & Node.js Dependencies

### 4.1. Installing Backend and Frontend Packages

Run **`1_INSTALL_FIRST_TIME.bat`** (or execute the commands below) to create the Python virtual environment (`.venv`), install all AI backend dependencies from `requirements.txt` (`fastapi`, `uvicorn`, `torch`, `torchvision`, `mediapipe`, `opencv-python`, `numpy`, `pydantic`), and install the React frontend packages:

```bash
python -m venv .venv
.venv\Scripts\activate
pip install --upgrade pip
pip install -r requirements.txt

cd fcaj-driver-monitoring
npm install
```

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/prereq-4-pip-npm-install.png" alt="Python requirements and installed dependencies for the FCAJ AI Backend" style="width: 90%; max-width: 1000px; border-radius: 8px;">
  <p><em>Figure 4 - Required Python AI libraries (FastAPI, PyTorch, MediaPipe, OpenCV, Uvicorn) configured for the local Edge environment.</em></p>
</div>

### 4.2. Verifying the Installation

After installing the dependencies, verify that the Python packages and frontend dependencies are available:

```bash
pip list
```

From the frontend directory, check the installed npm packages:

```bash
npm list --depth=0
```

If the commands complete without errors, the main Python backend and React frontend dependencies are ready for the next deployment steps.

---

## 5. Preparing the AWS Cloud Account & Target Region (`ap-southeast-1`)

For **Flow 2 – AWS Serverless Cloud**, sign in to the **[AWS Management Console](https://console.aws.amazon.com/)** and switch the active region in the top-right navigation bar to **Asia Pacific (Singapore) – `ap-southeast-1`**.

<div style="text-align: center; margin: 20px 0;">
  <img src="/NguyenMinhPhuong_Workshop/images/prereq-5-aws-region.png" alt="AWS Management Console configured to Asia Pacific Singapore ap-southeast-1" style="width: 92%; max-width: 1100px; border-radius: 8px;">
  <p><em>Figure 5 - Selecting the Asia Pacific (Singapore) ap-southeast-1 region in AWS Management Console for the six serverless services.</em></p>
</div>

### Summary of AWS Services & Security Readiness

- **Six AWS Services to Provision in Flow 2:** **Amazon DynamoDB**, **AWS Lambda** (with **AWS IAM** Execution Roles), **Amazon API Gateway**, **Amazon S3**, **Amazon CloudFront**, and **Amazon CloudWatch**.
- **Security Best Practices:** Apply **Least Privilege** IAM roles, enforce **HTTPS** via CloudFront for browser camera/audio permissions, and transmit **JSON metadata only** (approximately 220 bytes/event) to preserve driver privacy.

With all local and cloud prerequisites verified, we are ready to proceed to **Section 5.3** to launch and test **Flow 1 – Local Edge AI**.
