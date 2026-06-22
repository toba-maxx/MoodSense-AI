# 🎭 Real-Time Facial Emotion Detector Agent

[![Python Version](https://img.shields.io/badge/python-3.10%20%7C%203.11-blue.svg)](https://www.python.org/)
[![Framework](https://img.shields.io/badge/framework-Flask-lightgrey.svg)](https://flask.palletsprojects.com/)
[![Computer Vision](https://img.shields.io/badge/library-OpenCV-orange.svg)](https://opencv.org/)
[![Deep Learning](https://img.shields.io/badge/library-DeepFace-red.svg)](https://github.com/serengil/deepface)

An elegant, low-latency, real-time facial emotion analysis agent. Using a local webcam feed, the system processes video frames, performs deep-learning-based emotion inference using **DeepFace**, and projects the annotated stream directly onto a modern, responsive web dashboard built with **Flask** and **Tailwind CSS**.

---

## ✨ Key Features

- 🔄 **Real-Time MJPEG Streaming:** Minimal latency video pipeline feeding straight to browser clients.
- 🧠 **DeepFace Inference Engine:** Employs advanced neural network architectures to detect and analyze facial micro-expressions.
- ⚡ **Optimized Performance:** Configurable frame-skipping algorithm to ensure high FPS even on standard hardware.
- 💻 **Premium Web Interface:** A clean, dark-themed dashboard that monitors streaming status dynamically.
- 🔌 **Plug & Play Setup:** Fully local solution; no external cloud API dependencies.

---

## 🛠️ Tech Stack & Architecture

```mermaid
graph TD
    A[Webcam Feed] -->|Frames Captured| B(OpenCV Processor)
    B -->|Flip & Skip Optimization| C{DeepFace Analyzer}
    C -->|Infer Emotion| D[Draw Bounding Box & Label]
    D -->|JPEG Compression| E(Flask MJPEG Streamer)
    E -->|Route /video_feed| F[Tailwind Web UI]
```

- **OpenCV:** Handles frame extraction, pre-processing, mirror-flipping, and canvas annotation.
- **DeepFace:** Performs the facial analysis and dominant emotion extraction.
- **Flask:** Acts as the lightweight backend server serving the client UI and the multipart video stream.
- **Tailwind CSS:** Powers the responsive, clean dark-mode presentation interface.

---

## 🚀 Installation & Local Setup

### 1. Clone the Project

```bash
git clone https://github.com/toba-maxx/Facial-Emotion-Detector.git
cd Facial-Emotion-Detector
```

### 2. Prepare Virtual Environment

We recommend using **Python 3.10 or 3.11** for dependency compatibility.

```bash
# Create environment
python -m venv venv

# Activate environment
# On macOS/Linux:
source venv/bin/activate
# On Windows (PowerShell):
.\venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. ⚠️ Critical Step: Model Pre-download

DeepFace downloads model weights dynamically. To prevent download failures during runtime, manually position the facial expression model:

1. Download the weights file: [facial_expression_model_weights.h5](https://github.com/serengil/deepface_models/releases/download/v1.0/facial_expression_model_weights.h5)
2. Place the file inside your user directory under the following structure:
   - **Windows:** `C:\Users\<Your-Username>\.deepface\weights\facial_expression_model_weights.h5`
   - **macOS/Linux:** `/Users/<your-username>/.deepface/weights/facial_expression_model_weights.h5`

---

## ⚙️ Configuration Options

You can customize the application behavior inside the configuration block of [emotions_agent.py](file:///c:/Users/babaj/Documents/maxx/Facial-Emotion-Detector/emotions_agent.py):

| Variable | Default | Description |
| :--- | :--- | :--- |
| `FRAME_SKIP` | `10` | Frequency of running inference (e.g. analyze 1 in every 10 frames to optimize FPS). |
| `DETECTOR_BACKEND` | `'opencv'` | Backend detector used by DeepFace (e.g. `'opencv'`, `'mtcnn'`, `'retinaface'`). |
| `CAMERA_INDEX` | `1` | Camera device index (typically `0` for primary webcam, `1` for Mac secondary/virtual camera). |

---

## 🏃 Run the Application

Start the web server by executing:

```bash
python emotions_agent.py
```

Once initialized, navigate to the local portal:
👉 **[http://127.0.0.1:5001](http://127.0.0.1:5001)**

Enjoy real-time facial analytics directly inside your web browser!
