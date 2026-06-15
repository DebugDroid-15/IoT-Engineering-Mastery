# 📝 Chapter 02 Quiz: ESP Boards and Development Environment

## 🟢 Level 1: Beginner MCQs

---

## Q1. ESP32 is developed by:

A. Arduino
B. Raspberry Pi Foundation
C. Espressif Systems
D. Intel

### ✅ Answer:

C. Espressif Systems

**Explanation:** ESP32 and ESP8266 are developed by Espressif Systems for low-cost IoT applications.

---

## Q2. Which feature is available in ESP32 but not in ESP8266?

A. WiFi
B. UART
C. Bluetooth BLE
D. GPIO

### ✅ Answer:

C. Bluetooth BLE

**Explanation:** ESP32 includes Bluetooth Classic and BLE support, while ESP8266 only provides WiFi.

---

## Q3. Which communication protocol is built into both ESP32 and ESP8266?

A. WiFi
B. Zigbee
C. NFC
D. Ethernet

### ✅ Answer:

A. WiFi

---

## Q4. What is the maximum clock frequency of a typical ESP32?

A. 8 MHz
B. 16 MHz
C. 80 MHz
D. 240 MHz

### ✅ Answer:

D. 240 MHz

---

## Q5. Which software is commonly used by beginners to program ESP boards?

A. Photoshop
B. Arduino IDE
C. AutoCAD
D. MATLAB

### ✅ Answer:

B. Arduino IDE

---

## Q6. The CP2102 and CH340 chips are examples of:

A. Sensors
B. Microcontrollers
C. USB-to-UART converters
D. Memory chips

### ✅ Answer:

C. USB-to-UART converters

---

## Q7. Which button is often used when an ESP board fails to enter programming mode?

A. RESET
B. BOOT
C. POWER
D. SELECT

### ✅ Answer:

B. BOOT

---

## Q8. Which board generally has more GPIO pins?

A. ESP8266
B. ESP32
C. Both have the same number
D. Neither has GPIO

### ✅ Answer:

B. ESP32

---

## Q9. Which operating system can be used to develop ESP projects?

A. Windows only
B. Linux only
C. macOS only
D. Windows, Linux, and macOS

### ✅ Answer:

D. Windows, Linux, and macOS

---

## Q10. Which framework is officially developed by Espressif for advanced ESP programming?

A. TensorFlow
B. ESP-IDF
C. Node.js
D. ROS

### ✅ Answer:

B. ESP-IDF

---

# 🟡 Level 2: Application-Based Questions

---

## Q1. Your ESP32 is connected to the computer, but no COM port appears in Arduino IDE. How would you troubleshoot the problem?

### Answer:

Check:

* Whether the correct USB driver is installed.
* Whether the USB cable supports data transfer.
* Device Manager for missing devices.
* A different USB port or computer.
* The USB-to-UART chip type.

---

## Q2. A project requires Bluetooth communication with a mobile phone. Which board should you choose: ESP8266 or ESP32?

### Answer:

ESP32 should be selected because it supports Bluetooth Classic and BLE in addition to WiFi.

---

## Q3. Why might an engineer select ESP8266 instead of ESP32?

### Answer:

ESP8266 may be selected because:

* It is cheaper.
* The project only requires WiFi.
* Lower processing power is sufficient.
* The design needs fewer GPIOs.

Example: A simple WiFi temperature sensor.

---

## Q4. A developer wants to reduce battery usage in an IoT sensor node. Which ESP feature is important?

### Answer:

Power management modes such as:

* Modem sleep.
* Light sleep.
* Deep sleep.

These reduce power consumption and increase battery life.

---

## Q5. A project requires multiple sensors, Bluetooth communication, and multitasking. Which board is suitable and why?

### Answer:

ESP32 is suitable because it provides:

* More GPIO pins.
* Dual-core processing.
* Bluetooth support.
* More memory.
* FreeRTOS multitasking.

---

# 🔴 Level 3: Advanced Engineering Design Problems

---

# Design Problem 1: Smart Wearable Device

## Requirement

Design a wearable health monitoring device that measures heart rate and sends data to a smartphone.

### Hardware Selection

* ESP32
* Heart rate sensor
* Battery
* OLED display

### Communication

Bluetooth Low Energy (BLE)

### Design Considerations

* Low power consumption.
* Small size.
* Reliable wireless communication.
* Data security.

---

# Design Problem 2: Low-Cost WiFi Temperature Monitor

## Requirement

Create an inexpensive IoT temperature monitoring system.

### Hardware Selection

* ESP8266 NodeMCU
* Temperature sensor
* WiFi router

### Data Flow

```
Sensor
  ↓
ESP8266
  ↓
WiFi
  ↓
Cloud Dashboard
```

### Why ESP8266?

The application requires only WiFi, making ESP8266 a cost-effective solution.

---

# Design Problem 3: Industrial Sensor Gateway

## Requirement

Develop a gateway that collects data from multiple sensors and sends information to a cloud server.

### Recommended Hardware

ESP32

### Reasons

* Multiple GPIO interfaces.
* Higher processing power.
* More memory.
* Better communication options.

---

# Design Problem 4: Battery-Powered Environmental Sensor

## Challenge

A remote sensor must operate for six months on battery power.

### Engineering Solution

Use:

* ESP32 deep sleep mode.
* Efficient sensor reading intervals.
* Low-power sensors.
* Energy-efficient communication methods.

---

# Design Problem 5: Selecting a Controller for a Smart Robot

## Requirement

A robot requires:

* Multiple motors.
* Several sensors.
* Wireless control.
* Real-time tasks.

### Selection

ESP32.

### Reason

Its dual-core architecture, larger number of peripherals, and Bluetooth/WiFi capabilities make it suitable for robotics.

---

# 🏆 Chapter 02 Completion Checklist

After completing this chapter, you should be able to:

✅ Explain ESP32 architecture and features.

✅ Explain ESP8266 architecture and features.

✅ Compare ESP32 and ESP8266.

✅ Install Arduino IDE and board packages.

✅ Understand USB-to-UART drivers.

✅ Solve common upload and connection problems.

✅ Select the correct board for an IoT project.

---

# 🚀 Next Chapter

## Chapter 03: ESP Programming Basics

You will learn:

* Embedded C/C++ fundamentals.
* Arduino program structure.
* Variables and data types.
* Functions.
* Libraries.
* Serial communication.
* Writing your first complete ESP programs.

---

**Congratulations! You have successfully completed Chapter 02: ESP Boards and Development Environment.**
