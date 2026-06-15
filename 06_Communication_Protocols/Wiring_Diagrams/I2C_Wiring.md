# 🔗 I²C Wiring Diagrams

## Introduction

I²C communication uses only two signal wires:

* SDA (Serial Data)
* SCL (Serial Clock)

Multiple devices can share these two lines because every I²C device has a unique address.

---

# Basic ESP32 I²C Connection

Default ESP32 pins:

| Signal | GPIO    |
| ------ | ------- |
| SDA    | GPIO 21 |
| SCL    | GPIO 22 |

---

# ESP32 to BME280 Sensor

```
          ESP32                  BME280
       ------------          ---------------

       3.3V     -----------> VCC

       GND      -----------> GND

       GPIO21  -----------> SDA

       GPIO22  -----------> SCL
```

---

# ESP32 with OLED Display

Example: SSD1306 OLED

```
       ESP32               OLED Display
     -----------         ----------------

       3.3V   ----------> VCC

       GND    ----------> GND

       GPIO21 ----------> SDA

       GPIO22 ----------> SCL
```

---

# Multiple I²C Devices

Many devices can be connected on the same bus.

```
                 ESP32
                   |
        ------------------------
        |                      |
       SDA                    SCL
        |                      |
  -------------------------------
  |              |              |
 BME280        OLED           RTC
```

Each device responds only to its own address.

---

# Pull-Up Resistors

I²C lines require pull-up resistors.

Typical value:

```
4.7 kΩ
```

Connection:

```
3.3V
 |
[4.7 kΩ]
 |
SDA/SCL
 |
I²C Devices
```

Many sensor modules already include these resistors.

---

# Common Wiring Problems

## Device Not Detected

Check:

* SDA and SCL are not swapped.
* Device address is correct.
* Pull-up resistors are present.
* Voltage levels are compatible.

---

## Unstable Communication

Causes:

* Long wires.
* Electrical noise.
* Weak pull-up resistors.

---

# Summary

I²C minimizes wiring by allowing multiple sensors and modules to communicate through a shared two-wire bus.
