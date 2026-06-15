# ⚡ SPI Wiring Diagrams

## Introduction

SPI uses four main communication lines:

* MOSI – Master Out Slave In
* MISO – Master In Slave Out
* SCLK – Serial Clock
* CS – Chip Select

The master controls communication and selects the required slave device.

---

# ESP32 Default SPI Pins

Typical VSPI pins:

| Signal | GPIO    |
| ------ | ------- |
| MOSI   | GPIO 23 |
| MISO   | GPIO 19 |
| SCLK   | GPIO 18 |
| CS     | GPIO 5  |

---

# ESP32 to SD Card Module

```
       ESP32                  SD Card Module
    ------------            ----------------

      3.3V      -----------> VCC

      GND       -----------> GND

      GPIO23    -----------> MOSI

      GPIO19    <----------- MISO

      GPIO18    -----------> SCLK

      GPIO5     -----------> CS
```

---

# ESP32 to SPI TFT Display

```
        ESP32                  TFT Display
     ------------            --------------

      MOSI GPIO23 ----------> MOSI

      SCLK GPIO18 ----------> CLK

      CS GPIO5    ----------> CS

      GND          ---------> GND

      3.3V         ---------> VCC
```

---

# Multiple SPI Devices

All devices share:

* MOSI
* MISO
* SCLK

Each device requires a separate CS pin.

Example:

```
                  ESP32
                    |
      --------------------------------
      |              |               |
     MOSI           MISO            SCLK
      |              |               |
  ---------------------------------------
  |                                     |
 SD Card                            Display
  |                                     |
 CS GPIO5                         CS GPIO15
```

---

# Common SPI Wiring Problems

## Device Does Not Respond

Check:

* Correct CS pin.
* Proper SPI mode.
* Correct power supply.
* Loose connections.

---

## Data Corruption

Possible causes:

* High clock frequency.
* Long wires.
* Electrical interference.

Solutions:

* Reduce SPI speed.
* Use shorter connections.
* Improve grounding.

---

# Summary

SPI provides high-speed communication but requires more wiring than I²C. It is the preferred choice for displays, memory devices, and applications requiring fast data transfer.
