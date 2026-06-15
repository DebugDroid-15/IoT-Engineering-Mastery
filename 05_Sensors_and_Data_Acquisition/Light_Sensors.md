# Light_Sensors.md

# 💡 Light Sensors

## Introduction

Light sensors measure the intensity of light in the environment and convert it into an electrical signal.

They are important components in smart lighting and environmental monitoring systems.

---

# Types of Light Sensors

## 1. LDR (Light Dependent Resistor)

An LDR changes its resistance according to light intensity.

### Working Principle

```
Light Intensity ↑
       ↓
LDR Resistance ↓
       ↓
Voltage Change
       ↓
ESP32 ADC Reading
```

Characteristics:

* Low cost
* Easy interfacing
* Suitable for simple projects

---

## LDR Voltage Divider Circuit

```
3.3V
 |
LDR
 |
Output ------ ESP32 ADC
 |
10kΩ Resistor
 |
GND
```

---

## 2. Photodiode

A semiconductor device that converts light into electrical current.

Applications:

* Optical communication
* Light measurement
* Barcode scanners

---

## 3. Phototransistor

Similar to a transistor controlled by light instead of current.

Advantages:

* More sensitive than photodiodes
* Faster response than LDRs

---

# Reading Light Levels Using ESP32

The analog value from an LDR is measured using the ADC.

Typical logic:

```
Low Light
    ↓
High Resistance
    ↓
Different ADC Value
    ↓
Turn LED ON
```

---

# Applications

## Automatic Street Lighting

The system detects darkness and automatically switches lights ON.

## Mobile Devices

Used for automatic brightness adjustment.

## Agriculture

Measures sunlight exposure for plants.

---

# Common Issues

## Unstable Readings

Solutions:

* Add averaging in software.
* Use filtering capacitors.
* Avoid electrical noise.

---

# Summary

Light sensors allow IoT devices to react to environmental brightness and are widely used in automation and smart energy management.
