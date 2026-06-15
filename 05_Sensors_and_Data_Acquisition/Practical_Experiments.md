# 🧪 Practical Experiments: Sensors and Data Acquisition

## Introduction

Practical implementation is the foundation of IoT engineering. This laboratory manual provides hands-on experiments to understand how sensors collect real-world data, how ESP32 acquires and processes that data, and how intelligent IoT systems are created.

The experiments in this section cover:

* Temperature measurement
* Humidity monitoring
* Motion detection
* Light sensing
* ADC measurements
* Environmental monitoring
* Sensor calibration
* Data filtering techniques

---

# Experiment 1: Temperature Measurement Using LM35

## Objective

Measure ambient temperature using an LM35 analog temperature sensor and display the value on the Serial Monitor.

## Components Required

* ESP32
* LM35 sensor
* Breadboard
* Jumper wires

## Circuit Diagram

```
LM35               ESP32

VCC     -------->  3.3V
OUT     -------->  GPIO 34 (ADC)
GND     -------->  GND
```

## Working Principle

The LM35 produces an output voltage proportional to temperature.

```
Temperature ↑
       ↓
LM35 Voltage ↑
       ↓
ESP32 ADC Reading
       ↓
Temperature Display
```

## Expected Result

The Serial Monitor continuously displays room temperature in degrees Celsius.

---

# Experiment 2: Temperature and Humidity Monitoring Using DHT22

## Objective

Read both temperature and humidity data using a DHT22 sensor.

## Components Required

* ESP32
* DHT22 sensor
* 10 kΩ pull-up resistor

## Connection

```
DHT22             ESP32

VCC      ------>  3.3V
DATA     ------>  GPIO 4
GND      ------>  GND
```

## Output

Display:

```
Temperature: 28.5 °C
Humidity: 65 %
```

---

# Experiment 3: Motion Detection Alarm Using PIR Sensor

## Objective

Detect human movement and activate an alarm or LED.

## Components

* ESP32
* PIR Sensor
* LED
* 220 Ω resistor

## Circuit

```
PIR Sensor
    |
GPIO 5
    |
ESP32
    |
GPIO 2
    |
LED
```

## Operation

```
Human Movement
       ↓
PIR Detects Motion
       ↓
ESP32 GPIO HIGH
       ↓
LED/Buzzer Turns ON
```

---

# Experiment 4: Automatic Night Lamp Using LDR

## Objective

Automatically switch ON an LED when the surrounding light intensity decreases.

## Components

* ESP32
* LDR
* 10 kΩ resistor
* LED
* 220 Ω resistor

## Circuit

```
3.3V
 |
LDR
 |
ADC GPIO
 |
10kΩ
 |
GND
```

LED connection:

```
ESP32 GPIO
     |
220Ω Resistor
     |
LED
     |
GND
```

## Working

* Bright environment → LED OFF
* Dark environment → LED ON

---

# Experiment 5: ADC Measurement Using Potentiometer

## Objective

Understand analog-to-digital conversion by measuring variable voltage.

## Components

* ESP32
* 10 kΩ potentiometer

## Connection

```
3.3V
 |
Potentiometer
 |
GPIO 34 (ADC)
 |
GND
```

## Expected Result

Rotating the potentiometer changes the ADC value from approximately:

```
0 → 4095
```

---

# Experiment 6: Digital Temperature Sensor Using DS18B20

## Objective

Read accurate digital temperature data using the DS18B20 sensor.

## Components

* ESP32
* DS18B20
* 4.7 kΩ resistor

## Connection

```
3.3V
 |
4.7kΩ Pull-up
 |
DATA Pin
 |
ESP32 GPIO
```

## Advantages

* Higher accuracy
* Long cable support
* Digital communication reduces noise

---

# Experiment 7: Smart Weather Station

## Objective

Create a small environmental monitoring system.

## Sensors Used

* DHT22
* BME280
* Light sensor

## Parameters Monitored

* Temperature
* Humidity
* Atmospheric pressure
* Light intensity

## System Architecture

```
Sensors
   |
ESP32
   |
WiFi
   |
Cloud Dashboard
   |
User Mobile App
```

---

# Experiment 8: Motion-Based Security System

## Objective

Develop a simple home security system.

## Components

* ESP32
* PIR Sensor
* Buzzer
* LED

## Workflow

```
Motion Detection
       ↓
ESP32 Processing
       ↓
Activate Alarm
       ↓
Send Notification (IoT Version)
```

---

# Experiment 9: Sensor Calibration Exercise

## Objective

Learn how to improve sensor accuracy.

## Procedure

1. Take measurements from the sensor.
2. Compare values with a trusted reference device.
3. Calculate the error.
4. Apply a software correction factor.

### Error Formula

```
Error = Measured Value - Actual Value
```

---

# Experiment 10: Sensor Noise Filtering

## Objective

Reduce unstable sensor readings.

## Methods

### Hardware Filtering

Use:

* Capacitors
* Proper grounding
* Shielded wires

### Software Filtering

Average multiple readings.

Example:

```
Sensor Reading 1 = 100
Sensor Reading 2 = 102
Sensor Reading 3 = 101

Average = 101
```

---

# Experiment 11: Multi-Sensor Data Acquisition System

## Objective

Create an IoT node that collects data from multiple sensors.

## Components

* ESP32
* Temperature sensor
* Humidity sensor
* Light sensor
* Motion sensor

## Data Flow

```
Multiple Sensors
        |
        ↓
     ESP32
        |
        ↓
 Data Processing
        |
        ↓
 WiFi Communication
        |
        ↓
 Cloud Storage
        |
        ↓
 Dashboard
```

---

# Troubleshooting Guide

| Problem               | Possible Cause        | Solution                              |
| --------------------- | --------------------- | ------------------------------------- |
| Sensor not responding | Wrong wiring          | Check VCC, GND, and signal pins       |
| Incorrect values      | Poor calibration      | Calibrate using reference instruments |
| Unstable readings     | Electrical noise      | Use filtering and proper wiring       |
| ESP32 restarting      | Insufficient power    | Use stable power supply               |
| ADC values incorrect  | Wrong GPIO or voltage | Verify ADC pins and voltage range     |

---

# Mini Project Challenge 1: Smart Greenhouse Monitor

## Goal

Develop an IoT system that monitors plant conditions.

### Features

* Measure temperature
* Measure humidity
* Monitor light level
* Upload data to cloud
* Generate alerts

---

# Mini Project Challenge 2: Intelligent Room Automation

## Goal

Automate room devices using environmental data.

### Functions

* Turn lights ON when the room is dark.
* Turn fans ON when temperature increases.
* Detect human presence.
* Save energy automatically.

---

# Engineering Design Challenge

Design a battery-powered remote environmental monitoring station.

Consider:

* Low-power sensors
* Sleep modes
* Wireless communication
* Data accuracy
* Weather protection
* Long-term reliability

---

# Best Practices for Sensor Interfacing

✔ Always read the sensor datasheet.
✔ Verify voltage compatibility with ESP32.
✔ Use proper pull-up/pull-down resistors.
✔ Keep analog connections short.
✔ Calibrate sensors for accurate results.
✔ Use filtering techniques to reduce noise.
✔ Protect outdoor sensors from environmental damage.

---

# Chapter Summary

By completing these experiments, you have learned how to:

* Interface analog and digital sensors.
* Use ADC to measure real-world signals.
* Collect environmental data.
* Reduce measurement errors.
* Build multi-sensor IoT systems.
* Design practical monitoring and automation applications.

These skills form the foundation of advanced IoT systems such as smart homes, industrial monitoring, agriculture automation, and environmental sensing.

---

# 🎉 Chapter 05 Completed

You are now capable of designing an IoT sensing node that can:

✅ Collect real-world environmental data
✅ Interface multiple sensors with ESP32
✅ Convert analog signals using ADC
✅ Filter noisy sensor data
✅ Calibrate sensors for accuracy
✅ Prepare sensor data for cloud communication

---

## 🚀 Next Chapter: Communication Protocols

In the next chapter, you will learn:

* UART communication
* I²C communication
* SPI communication
* Master-slave architecture
* Data frames and timing
* Sensor communication buses
* Protocol comparison
* Practical ESP32 interfacing
