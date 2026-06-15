# 🌡️ Temperature Monitoring System

## Project Overview

This IoT project measures environmental temperature using a sensor and displays the measured value.

The system can be expanded to send temperature data to cloud dashboards.

---

# Objective

- Interface temperature sensors.
- Read sensor data.
- Understand environmental monitoring.

---

# Components Required

- ESP32
- DHT11/DHT22 sensor
- OLED Display (optional)
- Breadboard
- Jumper wires

---

# Architecture

```
Temperature
     |
DHT Sensor
     |
ESP32
     |
Display / Cloud
```

---

# Working Process

1. Sensor measures temperature.
2. ESP32 reads digital data.
3. Temperature value is processed.
4. Data is displayed or transmitted.

---

# Example Output

```
Temperature: 28°C
Humidity: 65%
Status: Normal
```

---

# Features

- Real-time monitoring.
- Expandable to cloud.
- Low-cost implementation.

---

# Applications

- Weather stations.
- Greenhouses.
- Server rooms.
- Home monitoring.

---

# Future Improvements

- Add WiFi and MQTT.
- Store historical data.
- Add mobile notifications.

---

# Difficulty

⭐ Beginner