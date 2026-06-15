# 😴 ESP32 Deep Sleep Mode

## Introduction

ESP32 is designed for battery-powered IoT applications and provides multiple power-saving modes. Deep Sleep is the most efficient low-power mode where the CPU, RAM, and most peripherals are turned off while a small portion of the chip remains active to wake the system.

Deep Sleep allows IoT devices to operate for months or even years using batteries.

---

# Why Use Deep Sleep?

Advantages:

- Extremely low power consumption.
- Longer battery life.
- Reduced heat generation.
- Suitable for remote IoT devices.

Applications:

- Weather stations.
- Agricultural sensors.
- Smart meters.
- Environmental monitoring.
- Wearable devices.

---

# ESP32 Power Modes

| Mode | Description | Power Consumption |
|---|---|---|
| Active Mode | CPU and peripherals running | Highest |
| Modem Sleep | CPU active, WiFi disabled when idle | Medium |
| Light Sleep | CPU paused, memory retained | Low |
| Deep Sleep | CPU off, only RTC active | Very Low |

---

# Deep Sleep Architecture

```
               ESP32
                 |
       -------------------
       |                 |
   Active Mode      Deep Sleep
       |                 |
     CPU ON          CPU OFF
     WiFi ON         WiFi OFF
       |                 |
     Execute Code    RTC Timer Active
```

---

# Wake-Up Sources

ESP32 can wake from Deep Sleep using different events.

## 1. Timer Wake-Up

The ESP32 wakes after a specific amount of time.

Example:

```
Wake Up Every 10 Minutes
        |
        ↓
 Read Sensor Data
        |
        ↓
 Send Data to Cloud
        |
        ↓
 Return to Sleep
```

---

## 2. External GPIO Wake-Up

A button or sensor can wake the ESP32.

Examples:

- Push button.
- Door sensor.
- Motion detector.

---

## 3. Touch Sensor Wake-Up

ESP32's touch pins can wake the device when touched.

Applications:

- Touch switches.
- Smart appliances.

---

# Deep Sleep Programming Example

```cpp
#include "esp_sleep.h"

void setup()
{
    Serial.begin(115200);

    Serial.println("ESP32 Awake");

    // Sleep for 10 seconds
    esp_sleep_enable_timer_wakeup(10 * 1000000);

    Serial.println("Entering Deep Sleep");

    esp_deep_sleep_start();
}

void loop()
{
}
```

---

# Deep Sleep Data Storage

Normal variables are erased during Deep Sleep because RAM is powered off.

To retain data, use RTC memory.

Example:

```cpp
RTC_DATA_ATTR int bootCount = 0;

void setup()
{
    bootCount++;

    Serial.println(bootCount);
}
```

---

# Deep Sleep IoT Workflow

```
Wake Up
   |
Read Sensors
   |
Connect WiFi
   |
Send Data to Cloud
   |
Disconnect WiFi
   |
Enter Deep Sleep
```

---

# Power Optimization Techniques

- Reduce WiFi usage time.
- Disable unnecessary peripherals.
- Increase sleep duration.
- Use efficient sensors.
- Lower CPU frequency when possible.

---

# Common Problems

## ESP32 Never Wakes Up

Check:

- Timer configuration.
- GPIO wake-up pin.
- Power supply.

---

## Data Lost After Sleep

Cause:

Normal RAM is cleared.

Solution:

Use RTC memory or external storage.

---

# Real-World Applications

## Smart Agriculture

The ESP32 wakes every hour, measures:

- Soil moisture.
- Temperature.
- Humidity.

It sends data to the cloud and returns to sleep.

---

## Wildlife Monitoring

Battery-powered sensors wake only when motion is detected.

---

# Summary

Deep Sleep is one of the most powerful features of ESP32. It enables low-power IoT devices by turning off most internal components while allowing the system to wake when required.