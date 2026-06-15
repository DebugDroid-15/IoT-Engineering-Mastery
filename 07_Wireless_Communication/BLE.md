# 🔵 BLE (Bluetooth Low Energy)

## Introduction

Bluetooth Low Energy (BLE) is a wireless communication technology designed for low power consumption while maintaining reliable short-range communication.

Unlike Bluetooth Classic, BLE is optimized for devices that operate for months or years on small batteries.

BLE is widely used in modern IoT products such as wearable devices, smart sensors, and healthcare equipment.

---

# Why BLE is Important in IoT

BLE provides:

* Very low power consumption
* Direct smartphone connectivity
* No WiFi router requirement
* Secure communication
* Small data packet transfer

---

# BLE Architecture

BLE communication is based on a Client-Server model.

```
Smartphone (Client)
          |
          |
     BLE Connection
          |
          |
ESP32 BLE Server
          |
          |
 Sensors / Actuators
```

---

# GATT (Generic Attribute Profile)

GATT defines how data is organized and exchanged in BLE.

It consists of:

## Services

Services represent a collection of related data.

Examples:

* Heart Rate Service
* Battery Service
* Temperature Service

---

## Characteristics

Characteristics contain actual data.

Examples:

* Temperature value
* Humidity value
* Device status

---

# BLE Roles

## Peripheral

A low-power device that advertises data.

Examples:

* Fitness tracker
* ESP32 sensor node

---

## Central

A device that scans and connects to peripherals.

Examples:

* Smartphone
* Computer

---

# BLE Communication Process

```
Advertising
     |
     ↓
Scanning
     |
     ↓
Connection
     |
     ↓
Service Discovery
     |
     ↓
Data Exchange
```

---

# ESP32 BLE Server Example

```cpp
#include <BLEDevice.h>
#include <BLEServer.h>

void setup()
{
    Serial.begin(115200);

    BLEDevice::init("ESP32_BLE_Device");

    BLEServer *server = BLEDevice::createServer();

    Serial.println("BLE Server Started");
}

void loop()
{
}
```

---

# BLE Advantages

* Very low power consumption
* Good battery life
* Smartphone support
* Secure communication
* Suitable for wearable devices

---

# BLE Limitations

* Lower data rate compared to WiFi
* Short communication distance
* Not suitable for large file transfers

---

# Real-World Applications

* Fitness bands
* Medical sensors
* Smart locks
* Wireless beacons
* Asset tracking systems

---

# Security Features

BLE supports:

* Pairing
* Authentication
* Encryption

These protect communication from unauthorized access.

---

# Best Practices

✔ Use encryption for sensitive data.
✔ Reduce advertising frequency to save power.
✔ Disconnect when communication is complete.
✔ Use sleep modes in battery devices.

---

# Summary

BLE is one of the most important technologies in modern IoT because it enables low-power wireless communication between sensors, mobile devices, and embedded systems.
