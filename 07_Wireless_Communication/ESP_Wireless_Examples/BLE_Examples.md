# 🔵 BLE Examples for ESP32

## Introduction

Bluetooth Low Energy (BLE) enables ESP32 to communicate with smartphones and other BLE devices while consuming very little power.

This section covers practical BLE examples for IoT applications.

---

# Example 1: Basic BLE Server

## Objective

Create an ESP32 BLE server that can be discovered by a smartphone.

## Arduino Code

```cpp
#include <BLEDevice.h>
#include <BLEServer.h>

void setup()
{
    Serial.begin(115200);

    BLEDevice::init("ESP32_BLE_Server");

    BLEServer *server = BLEDevice::createServer();

    Serial.println("BLE Server Started");
}

void loop()
{
}
```

---

## Expected Result

The ESP32 appears in the smartphone BLE scanner as:

```
ESP32_BLE_Server
```

---

# Example 2: BLE Sensor Data Transmission

## Objective

Transmit sensor information wirelessly using BLE characteristics.

### System Architecture

```
Temperature Sensor
        |
        ↓
      ESP32
        |
        ↓
 BLE Characteristic
        |
        ↓
 Smartphone Application
```

---

## Example Data

```
Temperature: 26.5°C
Humidity: 60%
```

---

# Example 3: BLE Controlled LED

## Objective

Control an LED using commands from a smartphone.

### Components Required

* ESP32
* LED
* 220 Ω resistor
* BLE mobile application

---

### Working Flow

```
Smartphone
      |
 BLE Command
      |
 ESP32 BLE Server
      |
 GPIO Output
      |
 LED
```

Commands:

```
ON  → LED ON

OFF → LED OFF
```

---

# Example 4: BLE Beacon

## Objective

Broadcast small packets of information to nearby devices.

### Applications

* Indoor navigation
* Asset tracking
* Smart retail systems
* Attendance systems

---

# Example 5: Low-Power BLE Sensor Node

## Objective

Design a battery-powered sensor device.

### Workflow

```
Wake Up
   |
Read Sensor
   |
Send BLE Data
   |
Disconnect
   |
Deep Sleep
```

---

# BLE Debugging and Troubleshooting

| Problem            | Solution                               |
| ------------------ | -------------------------------------- |
| Device not visible | Check advertising settings             |
| Connection failure | Verify pairing and permissions         |
| Low battery life   | Increase sleep duration                |
| Data errors        | Verify characteristics and data format |

---

# Mini Project: BLE Health Monitor

## Components

* ESP32
* Pulse sensor
* Temperature sensor
* Smartphone

## Functions

* Read body parameters
* Transmit data using BLE
* Display information on mobile application

---

# Best Practices

✔ Keep BLE advertisements short.
✔ Use encryption for sensitive data.
✔ Enable deep sleep for battery devices.
✔ Minimize unnecessary data transmission.

---

# Summary

BLE is ideal for battery-powered IoT devices because it provides reliable communication with very low energy consumption. It is widely used in wearables, healthcare devices, and smart sensors.
