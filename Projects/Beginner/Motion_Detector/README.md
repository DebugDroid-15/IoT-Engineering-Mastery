# 🚨 Motion Detection System

## Project Overview

This project detects human movement using a PIR sensor and triggers an action such as an LED, buzzer, or notification.

It forms the basis of security and automation systems.

---

# Components Required

- ESP32
- PIR Motion Sensor
- LED/Buzzer
- Resistors
- Jumper wires

---

# System Architecture

```
Human Movement
        |
 PIR Sensor
        |
 ESP32 GPIO
        |
 Alarm / Notification
```

---

# Working Principle

The PIR sensor detects changes in infrared radiation caused by moving objects.

When motion is detected, the sensor sends a digital HIGH signal to the ESP32.

The ESP32 activates an alarm or other connected device.

---

# Program Flow

```
Start
 |
Read PIR Sensor
 |
Motion Detected?
 |
Yes ---- No
 |
Activate Alarm
```

---

# Features

- Low power consumption.
- Real-time detection.
- Simple hardware design.

---

# Applications

- Home security.
- Automatic lighting.
- Smart surveillance.
- Intruder alarms.

---

# Future Improvements

- Add camera module.
- Send mobile alerts.
- Store detection history.
- Integrate with cloud.

---

# Difficulty Level

⭐ Beginner