# 🌡️ Temperature Sensors

## Introduction

Temperature is one of the most commonly measured physical parameters in electronics and IoT systems. Temperature sensors convert thermal energy into electrical signals that can be measured and processed by microcontrollers.

They are used in:

* Smart homes
* Weather stations
* Industrial automation
* Healthcare devices
* Refrigeration systems
* Battery monitoring
* Automotive systems

---

# How Temperature Sensors Work

Temperature sensors detect changes in thermal energy and convert those changes into electrical signals.

General process:

```
Environmental Temperature
           |
           ↓
   Temperature Sensor
           |
           ↓
 Electrical Signal
           |
           ↓
 ESP32 / Microcontroller
           |
           ↓
 Data Processing & Display
```

---

# Types of Temperature Sensors

## 1. Thermistor

A thermistor is a resistor whose resistance changes with temperature.

### Types

### NTC (Negative Temperature Coefficient)

* Resistance decreases as temperature increases.
* Most commonly used.

Example:

```
Temperature ↑ → Resistance ↓
```

### PTC (Positive Temperature Coefficient)

* Resistance increases as temperature increases.

Example:

```
Temperature ↑ → Resistance ↑
```

---

## 2. LM35 Temperature Sensor

The LM35 is an analog temperature sensor.

Features:

* Output proportional to temperature.
* No calibration required.
* Low cost and simple interfacing.

### Specifications

| Parameter   | Value           |
| ----------- | --------------- |
| Output      | Analog voltage  |
| Range       | -55°C to +150°C |
| Sensitivity | 10 mV/°C        |

---

### LM35 Connection

```
        LM35
      +-------+
VCC --| VCC   |
OUT --| Signal|---- ESP32 ADC
GND --| GND   |
      +-------+
```

---

### Temperature Calculation

Formula:

```
Temperature (°C) = Voltage × 100
```

Example:

```
Output Voltage = 0.25 V

Temperature = 0.25 × 100

Temperature = 25°C
```

---

## 3. DS18B20 Digital Temperature Sensor

The DS18B20 provides digital temperature measurements.

Features:

* High accuracy
* Digital communication
* Unique device ID
* Multiple sensors can share one data line

---

### Communication Protocol

DS18B20 uses the **1-Wire protocol**.

Connection:

```
DS18B20
   |
   |
ESP32 GPIO
   |
4.7 kΩ Pull-up
   |
3.3V
```

---

### Specifications

| Parameter | Value           |
| --------- | --------------- |
| Range     | -55°C to +125°C |
| Accuracy  | ±0.5°C          |
| Interface | 1-Wire          |

---

## 4. Digital Temperature Sensors

Examples:

* DHT11
* DHT22
* BME280

Advantages:

* Easy interfacing
* Digital output
* Better noise immunity

---

# Temperature Sensor Selection

| Sensor     | Type    | Accuracy  | Application              |
| ---------- | ------- | --------- | ------------------------ |
| Thermistor | Analog  | Medium    | General sensing          |
| LM35       | Analog  | Good      | Education, projects      |
| DS18B20    | Digital | High      | Industrial monitoring    |
| DHT22      | Digital | Good      | Weather stations         |
| BME280     | Digital | Very high | Environmental monitoring |

---

# Calibration

Real sensors may have small measurement errors.

Calibration methods:

* Compare with a reference thermometer.
* Apply software correction factors.
* Perform multiple measurements.

---

# Noise Reduction Techniques

Analog sensors may be affected by electrical noise.

Methods:

* Use short wires.
* Add filtering capacitors.
* Average multiple readings.
* Use proper grounding.

---

# IoT Applications

## Smart Home

Applications:

* Automatic air conditioning.
* Smart thermostats.
* Fire detection systems.

---

## Industrial IoT

Applications:

* Machine health monitoring.
* Motor temperature measurement.
* Equipment safety.

---

## Agriculture

Applications:

* Greenhouse monitoring.
* Crop storage temperature control.

---

# Common Problems

## Incorrect Readings

Possible causes:

* Wrong calibration.
* Incorrect ADC reference.
* Loose wiring.

---

## Unstable Data

Possible causes:

* Electrical noise.
* Long cables.

Solution:

* Add filtering and averaging.

---

# Summary

Temperature sensors are fundamental components in IoT systems. They allow electronic devices to monitor environmental conditions, make decisions, and automate processes.

Choosing the correct sensor depends on accuracy requirements, communication method, cost, and environmental conditions.
