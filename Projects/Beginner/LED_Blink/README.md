# 💡 LED Blink Project

## Project Overview

LED Blink is the first and most fundamental embedded systems project. It demonstrates how a microcontroller controls digital output pins to interact with external hardware.

The project repeatedly turns an LED ON and OFF with a predefined delay.

---

# Objective

- Understand GPIO output.
- Learn basic programming logic.
- Understand digital HIGH and LOW signals.
- Learn circuit connections.

---

# Components Required

| Component | Quantity |
|---|---|
| ESP32/ESP8266 | 1 |
| LED | 1 |
| 220Ω Resistor | 1 |
| Breadboard | 1 |
| Jumper Wires | Few |
| USB Cable | 1 |

---

# Circuit Diagram

```
ESP32 GPIO
     |
220Ω Resistor
     |
    LED
     |
    GND
```

---

# Working Principle

The microcontroller sets the GPIO pin HIGH to supply voltage to the LED, turning it ON.

When the GPIO pin becomes LOW, current stops flowing and the LED turns OFF.

This cycle repeats continuously.

---

# Software Architecture

```
Setup GPIO
      |
Start Loop
      |
LED ON
      |
Delay
      |
LED OFF
      |
Delay
      |
Repeat
```

---

# Basic Arduino Logic

```cpp
digitalWrite(LED, HIGH);
delay(1000);

digitalWrite(LED, LOW);
delay(1000);
```

---

# Skills Learned

- GPIO programming.
- Arduino IDE basics.
- Digital electronics.
- Embedded program structure.

---

# Possible Improvements

- Control multiple LEDs.
- Use PWM brightness control.
- Add button control.
- Create LED patterns.

---

# Difficulty Level

⭐ Beginner

---

# Project Outcome

This project builds the foundation required for every embedded and IoT application.