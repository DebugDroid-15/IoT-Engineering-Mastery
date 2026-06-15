# 🟠 ESP8266 Overview

## Introduction

ESP8266 is a low-cost WiFi-enabled microcontroller developed by **Espressif Systems**.

It became one of the first affordable chips that allowed hobbyists and engineers to connect embedded devices directly to the internet.

ESP8266 played a major role in the growth of DIY IoT systems.

---

# ESP8266 Architecture

```
              +----------------+
              |   ESP8266 SoC  |
              +----------------+
                      |
        ------------------------------
        |              |             |
        ▼              ▼             ▼
     CPU            Memory        WiFi
  Tensilica        RAM/Flash    802.11 b/g/n
     LX106
```

---

# Main Features

* Single-core 32-bit processor
* Clock speed up to 80 MHz (160 MHz overclock)
* Built-in WiFi
* Multiple GPIO pins
* ADC support
* UART, SPI, and I²C communication
* Low power operation

---

# Processor

The ESP8266 uses a:

* Tensilica L106 32-bit RISC processor

Responsibilities:

* Executing user programs
* Processing sensor data
* Managing WiFi communication

---

# Memory

ESP8266 contains:

* SRAM for runtime data
* External flash memory for firmware storage

---

# Wireless Connectivity

ESP8266 supports:

* 2.4 GHz WiFi
* Station mode
* Access Point mode

It can:

* Connect to routers
* Host simple web servers
* Send data to cloud platforms

---

# GPIO Functionality

ESP8266 GPIO pins can perform:

* Digital input/output
* PWM
* Communication interfaces

Examples:

* LED control
* Relay operation
* Sensor interfacing

---

# ADC

ESP8266 contains one ADC channel.

Applications:

* Light sensors
* Potentiometers
* Analog measurements

---

# Power Modes

ESP8266 supports:

| Mode        | Description                   |
| ----------- | ----------------------------- |
| Active      | Normal operation              |
| Modem Sleep | WiFi disabled temporarily     |
| Light Sleep | CPU paused with quick wake-up |
| Deep Sleep  | Lowest power consumption      |

---

# Common ESP8266 Boards

Popular boards:

* NodeMCU
* Wemos D1 Mini
* ESP-01

---

# Advantages

* Extremely low cost
* Built-in WiFi
* Simple programming
* Large online community
* Suitable for small IoT devices

---

# Limitations

* No Bluetooth support
* Fewer GPIO pins
* Lower performance than ESP32
* Less memory

---

# Applications

ESP8266 is used in:

* Smart switches
* IoT sensors
* Home automation
* Weather stations
* Remote monitoring systems

---

# Programming Platforms

ESP8266 supports:

* Arduino IDE
* PlatformIO
* ESP-IDF (limited support)
* MicroPython

---

# Example IoT System Using ESP8266

```
Temperature Sensor
          |
          ▼
      ESP8266
          |
          ▼
        WiFi
          |
          ▼
    Cloud Server
          |
          ▼
    Mobile Dashboard
```

---

# Summary

ESP8266 made IoT development affordable by integrating WiFi with a programmable microcontroller. Although ESP32 provides better performance, ESP8266 remains a useful choice for simple, low-cost IoT applications.

---

# Next Topic

➡️ ESP32 vs ESP8266 Board Comparison
