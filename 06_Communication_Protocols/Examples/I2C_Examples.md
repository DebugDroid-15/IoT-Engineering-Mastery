# 🔗 I²C Communication Examples

## Introduction

I²C allows multiple devices to communicate using only two wires: SDA and SCL.

This makes it perfect for connecting sensors and displays to ESP32.

---

# Example 1: Initializing I²C on ESP32

## Code

```cpp
#include <Wire.h>

void setup()
{
    Serial.begin(115200);

    Wire.begin();

    Serial.println("I2C Initialized");
}

void loop()
{
}
```

---

# Example 2: I²C Scanner

## Objective

Find the addresses of connected I²C devices.

## Code

```cpp
#include <Wire.h>

void setup()
{
    Wire.begin();
    Serial.begin(115200);

    Serial.println("Scanning...");
}

void loop()
{
    byte error, address;

    for(address = 1; address < 127; address++)
    {
        Wire.beginTransmission(address);

        error = Wire.endTransmission();

        if(error == 0)
        {
            Serial.print("Device found at 0x");
            Serial.println(address, HEX);
        }
    }

    delay(5000);
}
```

---

# Example Output

```
Device found at 0x3C
Device found at 0x76
```

Meaning:

* 0x3C → OLED Display
* 0x76 → BME280 Sensor

---

# Example 3: Reading Data from a BME280 Sensor

## Components

* ESP32
* BME280 Sensor

## Data Received:

```
Temperature: 27.5°C

Humidity: 65%

Pressure: 1008 hPa
```

---

## Working Flow

```
ESP32
  |
I²C Bus
  |
BME280 Sensor
  |
Environmental Data
```

---

# Example 4: OLED Display Communication

The ESP32 sends text and graphics commands to an SSD1306 OLED display over I²C.

Applications:

* Weather stations
* Sensor dashboards
* Battery indicators
* IoT displays

---

# Common I²C Issues

| Problem             | Solution                 |
| ------------------- | ------------------------ |
| Device not detected | Check address and wiring |
| No communication    | Check SDA and SCL        |
| Random failures     | Add pull-up resistors    |
| Wrong values        | Verify sensor library    |

---

# Summary

I²C is an excellent protocol for connecting multiple low-speed devices using minimal wiring.
