# 📷 Raspberry Pi Camera Module

## Introduction

The Raspberry Pi Camera allows image and video capture for applications such as surveillance, robotics, machine vision, and AI-based systems.

Modern Raspberry Pi cameras can capture high-resolution images and support real-time video streaming.

---

# Camera Hardware Architecture

```
Camera Module
      |
CSI Ribbon Cable
      |
Raspberry Pi
      |
Image Processing
      |
Storage / AI / Cloud
```

---

# Camera Applications

- Security surveillance.
- Face recognition.
- Object detection.
- Robot vision.
- Time-lapse photography.
- Smart agriculture monitoring.

---

# Connecting the Camera

Steps:

1. Power OFF Raspberry Pi.
2. Connect the camera using the CSI cable.
3. Power ON the device.
4. Enable camera support.

---

# Checking Camera Detection

Use:

```bash
libcamera-hello
```

If the camera is working, a preview window appears.

---

# Capture an Image

Command:

```bash
libcamera-jpeg -o image.jpg
```

---

# Record Video

Command:

```bash
libcamera-vid -o video.h264 -t 10000
```

Records a 10-second video.

---

# Python Camera Programming

Using Picamera2:

Install:

```bash
sudo apt install python3-picamera2
```

Basic example:

```python
from picamera2 import Picamera2
import time

camera = Picamera2()

camera.start()

time.sleep(2)

camera.capture_file("photo.jpg")
```

---

# Image Processing with OpenCV

Install:

```bash
pip install opencv-python
```

Example applications:

- Object detection.
- Color detection.
- Motion tracking.
- Face recognition.

---

# Camera Data Flow in IoT

```
Camera
   |
Raspberry Pi
   |
Image Processing
   |
AI Model
   |
Cloud Dashboard
```

---

# Video Streaming

The Raspberry Pi can stream video to:

- Web dashboards.
- Mobile applications.
- Cloud platforms.

Technologies used:

- HTTP Streaming.
- WebRTC.
- RTSP.

---

# Performance Optimization

- Lower resolution when needed.
- Use hardware acceleration.
- Process images at intervals.
- Compress images before uploading.

---

# Security Considerations

Protect camera systems using:

- User authentication.
- Encrypted communication.
- Secure cloud storage.

---

# Example IoT Project

## Smart Security Camera

Features:

- Motion detection.
- Image capture.
- Cloud upload.
- Mobile alerts.

---

# Summary

The Raspberry Pi camera transforms IoT devices into intelligent vision systems capable of monitoring, recognizing, and analyzing their environment.