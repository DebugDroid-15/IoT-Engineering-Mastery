# 💧 Humidity Sensors

## Introduction

Humidity refers to the amount of water vapor present in the atmosphere. Humidity sensors measure this moisture and provide data that can be used by IoT systems for environmental monitoring and automatic control.

Common applications:

* Weather stations
* Smart agriculture
* HVAC systems
* Greenhouses
* Storage facilities
* Smart homes

---

# Types of Humidity

## Absolute Humidity

The actual amount of water vapor present in air.

Unit:

```
grams of water per cubic meter (g/m³)
```

---

## Relative Humidity (RH)

The percentage of water vapor currently present compared to the maximum amount the air can hold at the same temperature.

Formula:

```
RH = (Current Water Vapor / Maximum Water Vapor) × 100%
```

Most IoT humidity sensors measure relative humidity.

---

# How Humidity Sensors Work

General operation:

```
Air Moisture
      |
      ↓
Humidity Sensitive Material
      |
      ↓
Electrical Change
      |
      ↓
Sensor Circuit
      |
      ↓
Digital/Analog Output
      |
      ↓
ESP32
```

---

# Types of Humidity Sensors

## 1. Capacitive Humidity Sensors

Most common modern humidity sensors.

Working principle:

* A special dielectric material absorbs moisture.
* Its capacitance changes with humidity.
* Electronics convert this change into a measurable signal.

Advantages:

* High accuracy
* Long lifespan
* Low power consumption

---

## 2. Resistive Humidity Sensors

Working principle:

* Moisture changes the resistance of a sensing material.

Advantages:

* Low cost
* Simple design

Disadvantages:

* Lower long-term stability.

---

# DHT11 Sensor

A popular beginner-friendly humidity and temperature sensor.

### Features

| Parameter         | Value               |
| ----------------- | ------------------- |
| Humidity Range    | 20–80% RH           |
| Temperature Range | 0–50°C              |
| Accuracy          | ±5% RH              |
| Communication     | Single-wire digital |

---

## DHT11 Connection

```
DHT11
 +------+
 | VCC  |---- 3.3V
 | DATA |---- ESP32 GPIO
 | GND  |---- GND
 +------+
```

---

# DHT22 Sensor

An improved version of DHT11.

Advantages:

* Better accuracy.
* Wider temperature range.
* Larger humidity measurement range.

---

### Comparison

| Feature           | DHT11  | DHT22    |
| ----------------- | ------ | -------- |
| Humidity Range    | 20–80% | 0–100%   |
| Temperature Range | 0–50°C | -40–80°C |
| Accuracy          | Lower  | Higher   |
| Cost              | Lower  | Higher   |

---

# BME280 Environmental Sensor

The BME280 can measure:

* Temperature
* Humidity
* Atmospheric pressure

Communication methods:

* I²C
* SPI

Applications:

* Weather stations.
* Altitude estimation.
* Environmental monitoring.

---

# Sensor Placement Considerations

Correct placement improves accuracy.

Avoid:

* Direct sunlight.
* Water exposure.
* Heat sources.
* Areas with poor airflow.

---

# IoT Applications

## Smart Agriculture

Uses:

* Soil and air condition monitoring.
* Greenhouse automation.

---

## Smart Buildings

Controls:

* Air conditioning.
* Ventilation.
* Energy efficiency.

---

## Weather Monitoring

Measures:

* Temperature trends.
* Humidity levels.
* Environmental conditions.

---

# Common Problems

## Sensor Gives Incorrect Data

Causes:

* Poor placement.
* Calibration errors.
* Environmental contamination.

---

## Slow Response

Causes:

* Low airflow.
* Sensor aging.

---

# Best Practices

✔ Place sensors in ventilated areas.
✔ Protect sensors from water droplets.
✔ Calibrate for critical applications.
✔ Use digital communication to reduce noise.

---

# Summary

Humidity sensors allow IoT systems to understand atmospheric conditions. Devices like DHT11, DHT22, and BME280 are widely used in weather stations, agriculture, and smart building applications.
