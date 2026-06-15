# 🔘 Buttons and Switches

## Introduction

Buttons and switches are basic input devices used to provide commands to a microcontroller.

A button allows a user to interact with an electronic system by creating or breaking an electrical connection.

Examples:

* Turning a device ON or OFF
* Selecting a menu option
* Starting a motor
* Triggering an alarm

---

# Types of Switches

## 1. Push Button

A momentary switch that changes state only while it is pressed.

Applications:

* Doorbells
* Keypads
* Reset buttons

---

## 2. Toggle Switch

Maintains its state until manually changed.

Applications:

* Power switches
* Mode selectors

---

## 3. Slide Switch

Uses a sliding mechanism to change connections.

Applications:

* Small electronic devices
* Configuration settings

---

# How a Push Button Works

A push button connects or disconnects a circuit.

Released:

```
Circuit Open
No Current Flow
```

Pressed:

```
Circuit Closed
Current Flows
```

---

# Button as Digital Input

A microcontroller reads a button as either:

| State       | Digital Value                    |
| ----------- | -------------------------------- |
| Not Pressed | LOW or HIGH (depends on circuit) |
| Pressed     | HIGH or LOW                      |

---

# Pull-Down Resistor Circuit

When the button is not pressed, the GPIO remains LOW.

```
VCC
 |
Button
 |
GPIO
 |
10kΩ
 |
GND
```

Operation:

* Button released → LOW
* Button pressed → HIGH

---

# Pull-Up Resistor Circuit

When the button is not pressed, the GPIO remains HIGH.

```
VCC
 |
10kΩ
 |
GPIO
 |
Button
 |
GND
```

Operation:

* Button released → HIGH
* Button pressed → LOW

---

# Internal Pull-Up in ESP32

The ESP32 contains internal pull-up resistors, reducing the need for external components.

Example:

```cpp
const int button = 4;

void setup()
{
    pinMode(button, INPUT_PULLUP);
    Serial.begin(115200);
}

void loop()
{
    if(digitalRead(button) == LOW)
    {
        Serial.println("Button Pressed");
    }
}
```

---

# Controlling an LED with a Button

System:

```
Button
  |
ESP32 GPIO
  |
Program Logic
  |
LED GPIO
  |
LED
```

Example:

```cpp
int button = 4;
int led = 2;

void setup()
{
    pinMode(button, INPUT_PULLUP);
    pinMode(led, OUTPUT);
}

void loop()
{
    if(digitalRead(button) == LOW)
    {
        digitalWrite(led, HIGH);
    }
    else
    {
        digitalWrite(led, LOW);
    }
}
```

---

# Button Debouncing

## What is Debouncing?

Mechanical buttons do not produce a clean transition when pressed.

Actual signal:

```
HIGH LOW HIGH LOW HIGH
```

The microcontroller may interpret this as multiple presses.

---

# Debouncing Methods

## Software Debouncing

Wait for a small time after detecting a change.

Example:

```cpp
delay(50);
```

---

## Hardware Debouncing

Use components such as:

* Resistors
* Capacitors
* Schmitt trigger circuits

---

# Advanced Button Features

## Short Press

A quick press and release.

Examples:

* Turning an LED ON/OFF

---

## Long Press

Button held for a specific duration.

Examples:

* Resetting a device
* Entering configuration mode

---

## Multiple Buttons

Used in:

* Control panels
* Keypads
* Remote controllers

---

# Common Problems

## Random Button Readings

Cause:

Floating GPIO input.

Solution:

Use pull-up or pull-down resistors.

---

## Multiple Triggers

Cause:

Mechanical bouncing.

Solution:

Implement debouncing.

---

## No Response

Check:

* Wiring
* GPIO configuration
* Program logic

---

# IoT Applications

Buttons are used in:

* Smart switches
* Door locks
* Alarm systems
* Industrial control panels
* Robot controllers
* Consumer electronics

---

# Summary

Buttons are simple but extremely important input devices. Understanding pull-up and pull-down circuits, GPIO configuration, and debouncing is necessary for building reliable embedded and IoT systems.
