# 💻 Digital Input and Output (Digital I/O)

## Introduction

Digital I/O refers to the transfer of binary signals between a microcontroller and external devices.

A digital signal has only two possible states:

* LOW (0)
* HIGH (1)

These two states represent the foundation of all digital electronic systems.

---

# Digital Logic Levels

The voltage corresponding to HIGH and LOW depends on the microcontroller.

Example:

For an ESP32:

| State | Voltage |
| ----- | ------- |
| LOW   | 0 V     |
| HIGH  | 3.3 V   |

For an Arduino Uno:

| State | Voltage |
| ----- | ------- |
| LOW   | 0 V     |
| HIGH  | 5 V     |

---

# Digital Input

Digital input allows a microcontroller to read an external binary signal.

Examples of digital inputs:

* Push buttons
* Switches
* PIR motion sensors
* Door sensors
* Magnetic sensors

---

## Example Circuit: Push Button

```
 VCC
  |
[Button]
  |
 GPIO Input
  |
[10kΩ Pull-down]
  |
 GND
```

### Operation

Button not pressed:

```
GPIO = LOW
```

Button pressed:

```
GPIO = HIGH
```

---

# Reading a Digital Input

Example: Reading a button state.

```cpp
int button = 4;

void setup()
{
    pinMode(button, INPUT);
    Serial.begin(115200);
}

void loop()
{
    int state = digitalRead(button);

    Serial.println(state);

    delay(100);
}
```

---

# Digital Output

Digital output allows the microcontroller to control devices by sending HIGH or LOW signals.

Examples:

* LEDs
* Buzzers
* Relay modules
* Transistor switches

---

# Controlling an LED

Circuit:

```
GPIO
 |
[220Ω Resistor]
 |
 LED
 |
GND
```

---

### Arduino Program

```cpp
int led = 2;

void setup()
{
    pinMode(led, OUTPUT);
}

void loop()
{
    digitalWrite(led, HIGH);
    delay(1000);

    digitalWrite(led, LOW);
    delay(1000);
}
```

---

# Digital I/O Timing

A microcontroller can switch digital pins millions of times per second.

Applications:

* Communication protocols
* Motor control
* Signal generation
* Data transmission

---

# Debouncing a Button

Mechanical buttons do not produce a perfectly clean signal.

Problem:

```
Press:
HIGH LOW HIGH LOW HIGH
```

The microcontroller may detect multiple presses.

Solution:

* Add a delay
* Use software filtering
* Use RC hardware debouncing

---

# Input vs Output Comparison

| Feature   | Input            | Output          |
| --------- | ---------------- | --------------- |
| Direction | Device → MCU     | MCU → Device    |
| Function  | Reads data       | Controls device |
| Examples  | Buttons, Sensors | LEDs, Motors    |

---

# Real-World Applications

## Smart Door Lock

Input:

* Fingerprint sensor
* Keypad

Output:

* Motor lock
* LED indicator
* Buzzer

---

## Home Automation

Input:

* Motion detector
* Light sensor

Output:

* Light relay
* Alarm system

---

# Summary

Digital I/O enables a microcontroller to communicate using binary signals. Inputs allow the system to sense events, while outputs allow it to control physical devices. Mastering digital I/O is the first step toward building practical embedded and IoT systems.
