# ⚡ Pulse Width Modulation (PWM)

## Introduction

Pulse Width Modulation (PWM) is a technique where a digital signal is rapidly switched between HIGH and LOW states to simulate an analog output.

PWM allows microcontrollers to control the amount of power delivered to electronic devices.

Common applications include:

* LED brightness control
* Motor speed control
* Servo positioning
* Audio signal generation

---

# Basic PWM Signal

A PWM signal consists of repeated pulses.

```
HIGH  ┌───┐     ┌───┐
      │   │     │   │
LOW───┘   └─────┘   └──── Time →
```

The amount of time the signal stays HIGH determines the output power.

---

# Important PWM Terms

## 1. Frequency

Frequency is the number of PWM cycles occurring every second.

Unit:

```
Hertz (Hz)
```

Example:

```
1000 Hz = 1000 cycles per second
```

Higher frequencies provide smoother control.

---

## 2. Duty Cycle

Duty cycle is the percentage of time a PWM signal remains HIGH during one cycle.

Formula:

```
Duty Cycle (%) = (ON Time / Total Period) × 100
```

---

## Duty Cycle Examples

### 0% Duty Cycle

```
LOW ─────────────────
```

Output:

* LED OFF
* Motor stopped

---

### 25% Duty Cycle

```
HIGH  ┌─┐
      │ │
LOW───┘ └────────
```

Output:

* Dim LED
* Slow motor

---

### 50% Duty Cycle

```
HIGH  ┌───┐
      │   │
LOW───┘   └───
```

Output:

* Medium brightness
* Medium motor speed

---

### 100% Duty Cycle

```
HIGH ─────────────────
```

Output:

* Maximum brightness
* Full motor speed

---

# PWM in ESP32

The ESP32 contains dedicated hardware PWM controllers called LEDC (LED Control).

Features:

* Multiple PWM channels
* Adjustable frequency
* Adjustable resolution
* Hardware-based generation

---

# LED Brightness Control Example

```cpp
int ledPin = 2;
int pwmChannel = 0;
int frequency = 5000;
int resolution = 8;

void setup()
{
    ledcSetup(pwmChannel, frequency, resolution);
    ledcAttachPin(ledPin, pwmChannel);
}

void loop()
{
    for(int duty = 0; duty <= 255; duty++)
    {
        ledcWrite(pwmChannel, duty);
        delay(10);
    }

    for(int duty = 255; duty >= 0; duty--)
    {
        ledcWrite(pwmChannel, duty);
        delay(10);
    }
}
```

The LED slowly increases and decreases in brightness, creating a fading effect.

---

# Motor Speed Control Using PWM

A DC motor's speed can be controlled by changing the PWM duty cycle.

System:

```
ESP32 PWM Output
        |
        ▼
   Motor Driver
        |
        ▼
     DC Motor
```

Why a motor driver?

Because a GPIO pin cannot provide enough current to directly power a motor.

Common drivers:

* L298N
* L293D
* MOSFET drivers

---

# Servo Control Using PWM

Servos use special PWM pulses to control position.

Typical values:

* 1 ms pulse → 0°
* 1.5 ms pulse → 90°
* 2 ms pulse → 180°

Applications:

* Robots
* Camera mounts
* Automated systems

---

# PWM vs True Analog Output

| Feature     | PWM            | Analog Output         |
| ----------- | -------------- | --------------------- |
| Signal Type | Digital pulses | Continuous voltage    |
| Generation  | Easier         | Requires DAC          |
| Efficiency  | High           | Lower in many systems |
| Common Use  | Motors, LEDs   | Audio, sensors        |

---

# Real-World IoT Applications

## Smart Lighting

PWM controls:

* Brightness
* Color intensity
* Power consumption

---

## Robotics

PWM controls:

* Motor speed
* Servo movement

---

## Environmental Systems

PWM controls:

* Fans
* Pumps
* Heating elements

---

# Common PWM Problems

## LED Flickering

Cause:

* PWM frequency too low.

Solution:

* Increase frequency.

---

## Motor Not Running Properly

Cause:

* Insufficient current.

Solution:

* Use a proper motor driver and power supply.

---

## Electrical Noise

Cause:

* Switching currents.

Solution:

* Add capacitors and proper grounding.

---

# Summary

PWM enables a digital microcontroller to achieve analog-like control by changing the duty cycle of a high-frequency digital signal. It is one of the most important techniques used in embedded systems, robotics, and IoT devices.
