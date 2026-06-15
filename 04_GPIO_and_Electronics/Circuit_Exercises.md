# 🧪 GPIO and Electronics Laboratory Exercises

## Introduction

Practical experiments are the foundation of embedded systems engineering. These exercises are designed to help students understand GPIO operation, digital signals, analog measurements, PWM control, and basic electronic components.

---

# Experiment 1: LED Blink

## Objective

Control an LED using a microcontroller GPIO pin.

## Components

* ESP32
* LED
* 220 Ω resistor
* Breadboard
* Jumper wires

## Circuit

```
ESP32 GPIO 2
       |
     220Ω
       |
      LED
       |
      GND
```

## Expected Result

The LED turns ON and OFF repeatedly.

---

# Experiment 2: Push Button Input

## Objective

Read a button press using a GPIO input.

## Components

* ESP32
* Push button
* 10 kΩ resistor
* Breadboard

## Circuit

```
3.3V
 |
Button
 |
GPIO 4
 |
10kΩ
 |
GND
```

## Expected Result

The ESP32 detects HIGH when the button is pressed.

---

# Experiment 3: LED Controlled by Button

## Objective

Use a button to control an LED.

## Components

* ESP32
* LED
* Button
* 220 Ω resistor
* 10 kΩ resistor

## Operation

* Button pressed → LED ON
* Button released → LED OFF

---

# Experiment 4: Potentiometer Reading

## Objective

Measure analog voltage using the ADC.

## Components

* ESP32
* 10 kΩ potentiometer

## Circuit

```
3.3V
 |
Potentiometer
 |
ADC GPIO
 |
GND
```

## Expected Result

The ADC value changes when the potentiometer is rotated.

---

# Experiment 5: LED Brightness Control Using PWM

## Objective

Control LED brightness using PWM.

## Components

* ESP32
* LED
* 220 Ω resistor

## Operation

Changing the PWM duty cycle changes the average power supplied to the LED.

---

# Experiment 6: RGB LED Color Mixing

## Objective

Generate different colors using PWM.

## Components

* ESP32
* RGB LED
* Three current limiting resistors

## Concept

By changing the brightness of red, green, and blue LEDs, millions of colors can be produced.

---

# Experiment 7: Automatic Night Lamp

## Objective

Use a light sensor to automatically control an LED.

## Components

* ESP32
* LDR
* Resistor
* LED

## Working Principle

* Bright environment → LED OFF
* Dark environment → LED ON

---

# Experiment 8: Motion Detection Alarm

## Objective

Detect movement using a PIR sensor.

## Components

* ESP32
* PIR sensor
* LED or buzzer

## Operation

```
Motion Detected
        |
        ↓
     ESP32 GPIO
        |
        ↓
     LED/Buzzer ON
```

---

# Experiment 9: Voltage Divider Measurement

## Objective

Understand how resistors divide voltage.

## Components

* Two resistors
* Multimeter
* Power supply

## Observation

Measure the output voltage and compare it with the calculated value using:

```
Vout = Vin × R2 / (R1 + R2)
```

---

# Experiment 10: PWM Motor Speed Control

## Objective

Control the speed of a DC motor.

## Components

* ESP32
* Motor driver
* DC motor
* External power supply

## System Diagram

```
ESP32 PWM
    |
Motor Driver
    |
DC Motor
```

---

# Troubleshooting Guide

| Problem             | Possible Cause   | Solution                |
| ------------------- | ---------------- | ----------------------- |
| LED does not glow   | Wrong polarity   | Reverse LED connections |
| Button not working  | Floating input   | Add pull resistor       |
| ADC values unstable | Electrical noise | Use filtering           |
| Motor does not run  | Low current      | Use proper driver       |
| ESP32 restarts      | Power issue      | Use stable supply       |

---

# Mini Project Challenge

## Smart Room Controller

Design a system that combines:

* Button input
* LED lighting
* Temperature sensing
* Automatic fan control using PWM

### Requirements

* Read sensor values.
* Make decisions using software.
* Control outputs through GPIO.

---

# Engineering Challenge

Design a battery-powered IoT device that:

* Uses sensors to collect data.
* Minimizes power consumption.
* Uses LEDs for status indication.
* Uses GPIO interrupts for button events.

Consider:

* Power efficiency.
* Component selection.
* Reliable circuit design.

---

# Summary

These experiments provide practical experience with digital inputs, outputs, analog sensing, PWM control, and basic electronic circuit design. Mastering these exercises forms the foundation for advanced IoT and embedded system development.
