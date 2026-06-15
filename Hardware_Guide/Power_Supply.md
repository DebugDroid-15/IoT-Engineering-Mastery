# 🔋 Power Supply Design for IoT Systems

## Introduction

A power supply is the foundation of every electronic system. A poorly designed power system can cause resets, communication failures, and hardware damage.

---

# Common Power Sources

## Batteries

Types:

- Lithium-ion (Li-ion).
- Lithium Polymer (LiPo).
- Alkaline.
- Lead-acid.

Applications:

- Portable devices.
- Drones.
- Wireless sensors.

---

## USB Power

Provides:

- 5V DC power.

Used for:

- Development boards.
- Raspberry Pi.
- ESP32 modules.

---

## Adapters

Convert AC mains electricity into DC voltage.

Common outputs:

- 5V.
- 9V.
- 12V.

---

# Voltage Regulation

Microcontrollers require stable voltage.

Example:

```
Battery
   |
Voltage Regulator
   |
3.3V ESP32
```

---

# Types of Regulators

## Linear Regulators

Examples:

- AMS1117.
- LM7805.

Advantages:

- Simple design.
- Low noise.

Disadvantages:

- Low efficiency.
- Generates heat.

---

## Switching Regulators

Examples:

- Buck converters.
- Boost converters.

Advantages:

- High efficiency.
- Suitable for batteries.

---

# Battery Capacity Calculation

Battery life depends on:

```
Battery Life (hours)
          =
Battery Capacity (mAh)
          /
Current Consumption (mA)
```

Example:

```
2000 mAh battery
Device current = 200 mA

Battery life = 10 hours
```

---

# Power Optimization Techniques

For IoT devices:

- Deep sleep modes.
- Efficient communication intervals.
- Low-power sensors.
- Efficient voltage regulators.

---

# Protection Circuits

Include:

- Fuse protection.
- Reverse polarity protection.
- Overcurrent protection.
- Battery management systems (BMS).

---

# Power Design Example

```
Solar Panel
      |
Battery Charger
      |
Li-ion Battery
      |
Buck Converter
      |
ESP32 + Sensors
```

---

# Common Power Problems

## Random Resets

Causes:

- Voltage drop.
- Insufficient current supply.

---

## Heating

Causes:

- Incorrect regulator choice.
- Excessive current.

---

# Engineering Tips

✔ Always calculate current requirements.

✔ Keep separate power for motors.

✔ Add capacitors near microcontrollers.

✔ Test under maximum load conditions.

---

# Summary

A reliable power system ensures stable operation, long battery life, and safety. Good power design is one of the most important skills for professional IoT engineers.