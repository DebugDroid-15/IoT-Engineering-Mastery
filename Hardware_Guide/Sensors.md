# 📡 Complete Sensor Guide for IoT

## Introduction

Sensors are devices that detect physical or environmental changes and convert them into electrical signals that can be processed by microcontrollers or computers.

They are the eyes and ears of every IoT system.

---

# Sensor Working Principle

```
Physical Quantity
        |
     Sensor
        |
Electrical Signal
        |
Microcontroller
        |
Data Processing
```

---

# Sensor Categories

## 1. Temperature Sensors

Examples:

- DHT11.
- DHT22.
- DS18B20.
- LM35.

Applications:

- Weather stations.
- HVAC systems.
- Industrial monitoring.

---

## 2. Humidity Sensors

Measure moisture in the air.

Examples:

- DHT22.
- BME280.

Applications:

- Agriculture.
- Greenhouses.
- Smart buildings.

---

## 3. Light Sensors

Examples:

- LDR.
- BH1750.

Applications:

- Automatic lighting.
- Camera exposure control.

---

## 4. Motion Sensors

Examples:

- PIR sensors.
- Radar sensors.

Applications:

- Security systems.
- Automatic doors.

---

## 5. Distance Sensors

Examples:

- Ultrasonic HC-SR04.
- LiDAR.

Applications:

- Robots.
- Obstacle avoidance.

---

## 6. Gas Sensors

Examples:

- MQ series sensors.

Detect:

- Smoke.
- LPG.
- Carbon monoxide.

---

## 7. Pressure Sensors

Examples:

- BMP280.
- BME280.

Applications:

- Weather prediction.
- Altitude measurement.

---

## 8. Position and Motion Sensors

Examples:

- Accelerometers.
- Gyroscopes.
- IMUs.

Applications:

- Drones.
- Robots.
- Wearables.

---

# Sensor Output Types

## Analog Sensors

Output a continuous voltage.

Example:

```
LM35 → Analog Voltage → ADC
```

---

## Digital Sensors

Output digital data.

Examples:

- DHT22.
- BME280.

Protocols:

- I2C.
- SPI.
- One-Wire.

---

# Sensor Selection Criteria

Consider:

- Accuracy.
- Range.
- Response time.
- Power consumption.
- Communication interface.
- Cost.

---

# Calibration

Calibration improves measurement accuracy.

Methods:

- Comparing with reference instruments.
- Software correction.
- Environmental compensation.

---

# Common IoT Sensor Network

```
Temperature
Humidity
Motion
Light
    |
 ESP32
    |
 Cloud
    |
 Dashboard
```

---

# Best Practices

✔ Avoid electrical noise.

✔ Use proper power supply.

✔ Calibrate critical sensors.

✔ Follow recommended operating conditions.

---

# Summary

Sensors provide the information that allows IoT systems to understand the physical world. Proper sensor selection and integration determine the reliability of an IoT product.