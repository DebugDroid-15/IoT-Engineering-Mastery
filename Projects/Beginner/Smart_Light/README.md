# 🌙 Automatic Smart Light

## Project Overview

The Smart Light automatically switches a lamp ON during darkness and turns it OFF when sufficient light is available.

It uses a Light Dependent Resistor (LDR) sensor to measure ambient light intensity.

---

# Objective

- Learn analog sensor interfacing.
- Understand automation.
- Create a real-world smart device.

---

# Components Required

| Component | Quantity |
|---|---|
| ESP32 | 1 |
| LDR Sensor | 1 |
| LED/Relay | 1 |
| Resistor | 1 |
| Breadboard | 1 |

---

# System Architecture

```
Ambient Light
       |
      LDR
       |
     ESP32 ADC
       |
 Decision Logic
       |
 LED / Relay
```

---

# Working Principle

The LDR changes its resistance based on light intensity.

The ESP32 reads the analog value through its ADC pin.

If the measured light is below a threshold, the controller switches ON the light.

---

# Program Logic

```
Read LDR Value
       |
Is Light Low?
       |
 Yes -------- No
  |            |
LED ON       LED OFF
```

---

# Features

- Automatic operation.
- Energy saving.
- Adjustable brightness threshold.

---

# Real-World Applications

- Street lights.
- Garden lighting.
- Home automation.
- Emergency lights.

---

# Future Improvements

- Add WiFi control.
- Create mobile dashboard.
- Add brightness control using PWM.
- Record energy usage.

---

# Difficulty Level

⭐ Beginner