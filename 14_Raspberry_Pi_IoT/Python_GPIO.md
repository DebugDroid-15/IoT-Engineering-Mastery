# 🐍 Python GPIO Programming on Raspberry Pi

## Introduction

GPIO (General Purpose Input Output) pins allow Raspberry Pi to communicate with external electronic components such as LEDs, buttons, sensors, motors, and displays.

Python is the most popular language for Raspberry Pi GPIO programming due to its simple syntax and extensive hardware libraries.

---

# Raspberry Pi GPIO Architecture

```
                 Raspberry Pi
                        |
                40-Pin GPIO Header
                        |
------------------------------------------------
|                     |                        |
Output Devices     Input Devices        Communication
LEDs, Relays       Buttons, Sensors     I2C, SPI, UART
```

---

# GPIO Numbering Modes

Raspberry Pi supports two GPIO numbering methods.

## 1. BCM Mode

Uses the Broadcom GPIO numbers.

Example:

```python
GPIO.setmode(GPIO.BCM)
```

---

## 2. BOARD Mode

Uses physical pin numbers.

Example:

```python
GPIO.setmode(GPIO.BOARD)
```

---

# Installing GPIO Library

Most Raspberry Pi OS versions include GPIO libraries.

Install manually:

```bash
sudo apt update
sudo apt install python3-rpi.gpio
```

---

# Basic LED Control

## Circuit

```
GPIO Pin
    |
220 Ω Resistor
    |
LED
    |
Ground
```

---

## Python LED Blink Program

```python
import RPi.GPIO as GPIO
import time

LED = 18

GPIO.setmode(GPIO.BCM)
GPIO.setup(LED, GPIO.OUT)

while True:
    GPIO.output(LED, True)
    time.sleep(1)

    GPIO.output(LED, False)
    time.sleep(1)
```

---

# Reading Button Input

## Circuit

```
3.3V
 |
Button
 |
GPIO Input
 |
Pull-down Resistor
 |
GND
```

---

## Python Button Program

```python
import RPi.GPIO as GPIO

BUTTON = 17

GPIO.setmode(GPIO.BCM)

GPIO.setup(BUTTON, GPIO.IN)

while True:
    if GPIO.input(BUTTON):
        print("Button Pressed")
```

---

# Using Internal Pull-Up and Pull-Down Resistors

Example:

```python
GPIO.setup(
    BUTTON,
    GPIO.IN,
    pull_up_down=GPIO.PUD_DOWN
)
```

---

# PWM Control

PWM allows control of:

- LED brightness.
- Servo motors.
- Motor speed.

Example:

```python
pwm = GPIO.PWM(18, 1000)

pwm.start(50)
```

---

# Sensor Communication

Raspberry Pi can communicate using:

## I2C

Examples:

- Temperature sensors.
- OLED displays.
- Accelerometers.

---

## SPI

Examples:

- ADC modules.
- Displays.
- High-speed sensors.

---

## UART

Examples:

- GPS modules.
- Microcontrollers.
- Communication modules.

---

# GPIO Interrupts

Interrupts allow the Raspberry Pi to respond immediately to events.

Example:

```
Button Press
      |
GPIO Interrupt
      |
Execute Function
```

Applications:

- Alarm systems.
- Counters.
- Motion detection.

---

# GPIO Cleanup

Always release GPIO resources:

```python
GPIO.cleanup()
```

---

# Real-World Projects

## Smart Home Controller

Uses GPIO to:

- Control relays.
- Read sensors.
- Activate alarms.

---

## Robot Controller

Uses GPIO for:

- Motor drivers.
- Encoders.
- Ultrasonic sensors.

---

# Best Practices

✔ Use 3.3V GPIO only.

✔ Never connect 5V directly to GPIO.

✔ Use resistors for LEDs.

✔ Use external driver circuits for high-power loads.

✔ Clean GPIO before exiting.

---

# Summary

Python GPIO programming allows Raspberry Pi to interact with the physical world, making it a powerful platform for robotics, automation, and IoT systems.