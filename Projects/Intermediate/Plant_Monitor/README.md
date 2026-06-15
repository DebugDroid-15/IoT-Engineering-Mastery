# 🌱 Smart Plant Monitoring System

## Project Overview

A Smart Plant Monitoring System automatically observes soil and environmental conditions to maintain healthy plant growth.

---

# Objective

- Monitor plant health.
- Automate irrigation.
- Learn sensor-based decision systems.
- Implement cloud monitoring.

---

# Components Required

| Component | Quantity |
|-----------|----------|
| ESP32 | 1 |
| Soil Moisture Sensor | 1 |
| DHT22 Sensor | 1 |
| Water Pump | 1 |
| Relay Module | 1 |
| Water Tank | 1 |

---

# System Architecture

```
Soil Sensor
Temperature Sensor
       |
      ESP32
       |
 Decision Algorithm
       |
 Water Pump
       |
 Irrigation
```

---

# Working Principle

The ESP32 continuously checks soil moisture levels. If the moisture value falls below a threshold, the controller automatically turns ON the water pump. The data can also be sent to a cloud dashboard.

---

# Features

- Automatic watering.
- Remote monitoring.
- Environmental logging.
- Water conservation.

---

# Data Flow

```
Sensors → ESP32 → Cloud → Dashboard → User
```

---

# Future Improvements

- Weather forecast integration.
- AI-based irrigation prediction.
- Solar-powered operation.
- Multiple plant zone control.

---

# Difficulty Level

⭐⭐ Intermediate