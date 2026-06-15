# 🔌 UART Wiring Diagrams

## Introduction

UART communication requires a direct connection between the transmitter (TX) and receiver (RX) pins of two devices. The most important rule in UART wiring is:

> TX of one device connects to RX of the other device.

Both devices must also share a common ground.

---

# Basic ESP32 to ESP32 UART Connection

```
        ESP32 #1                    ESP32 #2
     ----------------           ----------------
        TX GPIO17  -------------> RX GPIO16

        RX GPIO16 <------------- TX GPIO17

        GND       -------------- GND
```

---

# UART Connection with GPS Module

A GPS module continuously sends location data through UART.

Example: NEO-6M GPS

```
       NEO-6M GPS                ESP32
     ----------------       ----------------

          VCC      -------->  3.3V / 5V
          GND      -------->  GND
          TX       -------->  RX GPIO16
          RX       -------->  TX GPIO17
```

---

# UART Connection with GSM Module

Modules such as SIM800L communicate using UART.

```
       SIM800L                ESP32
    ---------------      ----------------

       TXD   ----------> RX GPIO16

       RXD   <---------- TX GPIO17

       GND   ----------> GND

       VCC   ----------> External Power Supply
```

⚠️ GSM modules usually require higher current than an ESP32 GPIO can provide. Always use a suitable power supply.

---

# UART Voltage Compatibility

Always verify voltage levels.

| Device           | Logic Level |
| ---------------- | ----------- |
| ESP32            | 3.3 V       |
| Arduino UNO      | 5 V         |
| Many GPS modules | 3.3 V       |
| Some GSM modules | 2.8–3.3 V   |

For 5 V devices, use a logic level converter.

---

# Common Wiring Errors

## 1. TX Connected to TX

Incorrect:

```
ESP32 TX -------- GPS TX
```

No communication occurs.

---

Correct:

```
ESP32 TX -------- GPS RX
ESP32 RX -------- GPS TX
```

---

## 2. Missing Ground

Problem:

* Random data
* No response

Solution:

Connect both grounds together.

---

# Summary

Reliable UART communication requires correct TX-RX crossover, common ground, matching baud rates, and compatible voltage levels.
