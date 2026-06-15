# 📝 Chapter 07 Quiz: Wireless Communication

## Overview

This assessment tests understanding of WiFi, Bluetooth, BLE, and wireless IoT system design.

Difficulty Levels:

* 🟢 Beginner MCQs
* 🟡 Application-Based Questions
* 🔴 Advanced Engineering Design Problems

---

# 🟢 Level 1: Beginner MCQs

## Q1. What frequency band does WiFi commonly use in ESP32?

A. 433 MHz
B. 2.4 GHz
C. 900 MHz
D. 60 GHz

### Answer:

**B. 2.4 GHz**

---

## Q2. Which wireless technology provides direct internet connectivity?

A. BLE
B. Bluetooth Classic
C. WiFi
D. RFID

### Answer:

**C. WiFi**

---

## Q3. Which technology is optimized for low power consumption?

A. WiFi
B. Bluetooth Classic
C. BLE
D. Ethernet

### Answer:

**C. BLE**

---

## Q4. In BLE, the device providing data is usually called:

A. Peripheral
B. Router
C. Gateway
D. Server Rack

### Answer:

**A. Peripheral**

---

## Q5. Which ESP32 feature allows it to create its own WiFi network?

A. Station Mode
B. Access Point Mode
C. Deep Sleep
D. UART Mode

### Answer:

**B. Access Point Mode**

---

## Q6. Bluetooth operates in which frequency band?

A. 2.4 GHz ISM
B. 5 GHz only
C. 433 MHz
D. Infrared spectrum

### Answer:

**A. 2.4 GHz ISM**

---

## Q7. Which communication is best for wearable devices?

A. Ethernet
B. WiFi
C. BLE
D. SPI

### Answer:

**C. BLE**

---

## Q8. A WiFi router is not required for:

A. Cloud IoT
B. Internet access
C. Bluetooth communication
D. Web server hosting through WiFi

### Answer:

**C. Bluetooth communication**

---

## Q9. What is the main advantage of WiFi over Bluetooth?

A. Lower power consumption
B. Longer range and internet connectivity
C. Lower cost only
D. No authentication required

### Answer:

**B. Longer range and internet connectivity**

---

## Q10. What is the purpose of BLE advertising?

A. Connecting to the internet
B. Broadcasting device availability
C. Increasing battery usage
D. Storing sensor data

### Answer:

**B. Broadcasting device availability**

---

# 🟡 Level 2: Application-Based Questions

## Q1. An ESP32 weather station loses WiFi connection frequently. How can reliability be improved?

### Answer:

* Implement automatic WiFi reconnection.
* Use signal strength monitoring.
* Improve antenna placement.
* Store sensor data locally during outages.
* Use a stable power supply.

---

## Q2. Why is BLE preferred over WiFi for fitness bands?

### Answer:

BLE consumes very little power, allowing battery-operated devices to run for weeks or months while maintaining smartphone connectivity.

---

## Q3. Design a smartphone-controlled LED system. Which communication technology would you choose and why?

### Answer:

Bluetooth Classic or BLE is suitable because:

* No internet connection is required.
* Smartphones support Bluetooth.
* Power consumption is low.
* The system is simple and inexpensive.

---

## Q4. How can wireless IoT communication be secured?

### Answer:

Methods include:

* Strong passwords.
* Encryption.
* Authentication.
* Secure pairing.
* Regular firmware updates.

---

## Q5. Why would a smart home use both WiFi and BLE?

### Answer:

A hybrid system allows:

* WiFi for cloud connectivity and remote control.
* BLE for low-power local sensors and wearable devices.

---

# 🔴 Level 3: Advanced Engineering Design Problems

---

## Design Problem 1: Smart Healthcare Wearable

### Requirements

* Monitor heart rate.
* Operate for several days on battery.
* Send data to a smartphone.

### Recommended Technology

BLE.

### Reason

Low power consumption and direct smartphone connectivity.

---

## Design Problem 2: Industrial Wireless Monitoring System

### Requirements

* Monitor machines.
* Upload data to cloud dashboards.
* Support remote access.

### Solution Architecture

```
Sensors
   |
ESP32
   |
WiFi
   |
Cloud Server
   |
Dashboard
```

---

## Design Problem 3: Smart Door Lock

### Requirements

* Local smartphone unlocking.
* Low power operation.
* Secure authentication.

### Solution

Use BLE with encrypted pairing and secure command verification.

---

## Design Problem 4: Agricultural Monitoring Network

### Requirements

* Multiple environmental sensors.
* Remote data viewing.
* Automatic alerts.

### Architecture

```
Temperature Sensor
Humidity Sensor
       |
      ESP32
       |
      WiFi
       |
 Cloud Platform
       |
 Mobile App
```

---

## Design Problem 5: Hybrid Smart Building System

### Objective

Create a building automation network using multiple wireless technologies.

### Solution

Use:

* BLE for wearable devices and battery sensors.
* WiFi for cameras, gateways, and cloud communication.

---

# 🏆 Chapter Completion Checklist

After completing this chapter, you should be able to:

✅ Configure ESP32 WiFi modes.
✅ Connect ESP32 to internet services.
✅ Build Bluetooth-based control systems.
✅ Understand BLE architecture.
✅ Create low-power wireless sensor systems.
✅ Choose suitable wireless technologies for different IoT applications.

---

# 🚀 Next Chapter

## Chapter 08: IoT Communication Protocols

You will learn:

* HTTP communication
* REST APIs
* MQTT protocol
* Publish/Subscribe model
* WebSockets
* Cloud communication

---

# 🎉 Congratulations

You have successfully completed the Wireless Communication chapter. You now have the knowledge to design WiFi, Bluetooth, and BLE-based IoT systems using ESP32 and ESP8266.
