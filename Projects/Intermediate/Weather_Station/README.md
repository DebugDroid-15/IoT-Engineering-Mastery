# 🌦️ IoT Weather Station

## Project Overview

An IoT Weather Station collects environmental information and uploads the data to a cloud dashboard for real-time monitoring and analysis.

---

# Objective

- Measure environmental conditions.
- Send sensor data to cloud platforms.
- Create historical data records.
- Visualize information using graphs.

---

# Components Required

| Component | Quantity |
|-----------|----------|
| ESP32 | 1 |
| DHT22 Sensor | 1 |
| BMP280 Pressure Sensor | 1 |
| Rain Sensor | 1 |
| OLED Display | 1 |
| WiFi Connection | 1 |

---

# System Architecture

```
Temperature
Humidity
Pressure
Rain Sensors
      |
     ESP32
      |
 WiFi MQTT/HTTP
      |
 Cloud Database
      |
 Web Dashboard
      |
      User
```

---

# Working Principle

Sensors continuously measure weather parameters. The ESP32 processes the readings and uploads them to a cloud server. Users can monitor real-time and historical weather data through dashboards.

---

# Features

- Real-time weather monitoring.
- Data logging.
- Graph visualization.
- Cloud connectivity.
- Alert notifications.

---

# Data Flow

```
Sensors → ESP32 → Internet → Cloud → Database → Dashboard
```

---

# Future Improvements

- Add wind speed sensor.
- GPS-based location tagging.
- Machine learning weather prediction.
- Solar-powered operation.

---

# Difficulty Level

⭐⭐ Intermediate