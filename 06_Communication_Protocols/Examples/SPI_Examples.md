# ⚡ SPI Communication Examples

## Introduction

SPI provides high-speed communication between a microcontroller and peripherals such as displays, memory devices, and sensors.

---

# Example 1: Initializing SPI on ESP32

## Code

```cpp
#include <SPI.h>

void setup()
{
    Serial.begin(115200);

    SPI.begin();

    Serial.println("SPI Started");
}

void loop()
{
}
```

---

# Example 2: Reading and Writing Data to an SD Card

## Components

* ESP32
* SPI SD Card Module

## Required Library

```cpp
#include <SPI.h>
#include <SD.h>
```

---

## Code Example

```cpp
#include <SPI.h>
#include <SD.h>

#define CS 5

void setup()
{
    Serial.begin(115200);

    if(SD.begin(CS))
    {
        Serial.println("SD Card Initialized");
    }
    else
    {
        Serial.println("SD Card Failed");
    }
}

void loop()
{
}
```

---

# Example 3: SPI TFT Display

## Components

* ESP32
* TFT Display

## Working

The ESP32 sends graphical data using:

* MOSI → Display data
* SCLK → Timing signal
* CS → Device selection

Applications:

* IoT dashboards
* Graph displays
* Touch interfaces

---

# Example 4: High-Speed Sensor Interface

Sensors such as accelerometers and ADC modules can use SPI for fast data transfer.

Example system:

```
ESP32
 |
SPI Bus
 |
Accelerometer
 |
Motion Data
```

---

# SPI Performance Optimization

For reliable communication:

* Use short wires.
* Choose proper clock speed.
* Configure correct SPI mode.
* Ensure proper grounding.

---

# Common SPI Issues

| Problem              | Solution              |
| -------------------- | --------------------- |
| Device not detected  | Check CS pin          |
| Incorrect data       | Verify SPI mode       |
| Communication errors | Lower SPI clock speed |
| System instability   | Improve power supply  |

---

# Real-World Projects Using SPI

## Data Logger

Components:

* ESP32
* SD Card
* Sensors

Function:

Store environmental data for later analysis.

---

## Smart Display System

Components:

* ESP32
* TFT Display
* Touch Sensor

Function:

Create interactive IoT dashboards.

---

# Summary

SPI is the fastest of the three common embedded communication protocols. It is suitable for applications requiring high-speed data transfer such as displays, memory devices, and advanced sensors.
