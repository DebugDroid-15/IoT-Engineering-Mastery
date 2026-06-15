# 💡 LEDs (Light Emitting Diodes)

## Introduction

A Light Emitting Diode (LED) is a semiconductor device that converts electrical energy into light. It is one of the most commonly used electronic components in embedded systems and IoT devices.

LEDs are widely used for:

* Status indication
* Display systems
* Notifications and alerts
* Lighting applications
* Communication systems
* Decorative effects

A simple LED blinking program is often the first project for beginners learning microcontrollers.

---

# How an LED Works

An LED is a **PN junction diode**.

When it is forward biased:

* Current flows through the semiconductor junction.
* Electrons combine with holes.
* Energy is released in the form of photons (light).

This phenomenon is known as **electroluminescence**.

---

# LED Structure

An LED has two terminals:

## 1. Anode (+)

* Positive terminal.
* Connected to the positive supply or GPIO output.

## 2. Cathode (-)

* Negative terminal.
* Connected to ground.

### Identifying LED Terminals

| Feature        | Anode    | Cathode |
| -------------- | -------- | ------- |
| Lead Length    | Longer   | Shorter |
| Internal Plate | Smaller  | Larger  |
| Connection     | Positive | Ground  |

---

# LED Symbol

```
      Light
       ↑ ↑
       |
   ----|>|----
      Anode
      Cathode
```

---

# Forward Voltage

Every LED requires a certain voltage before it starts glowing.

Typical values:

| LED Color | Forward Voltage |
| --------- | --------------- |
| Red       | 1.8 – 2.2 V     |
| Yellow    | 2.0 – 2.2 V     |
| Green     | 2.0 – 3.2 V     |
| Blue      | 3.0 – 3.5 V     |
| White     | 3.0 – 3.5 V     |

---

# Why a Current Limiting Resistor is Required

An LED does not automatically limit current.

Connecting an LED directly to a power source may allow excessive current to flow and permanently damage the LED or microcontroller pin.

A resistor is placed in series to control the current.

Circuit:

```
GPIO Pin
    |
    |
  [220Ω]
    |
    |
   LED
    |
   GND
```

---

# Calculating the Resistor Value

Ohm's law is used:

```
R = (V_supply - V_LED) / I_LED
```

Where:

* R = Resistor value (Ohms)
* V_supply = Supply voltage
* V_LED = LED forward voltage
* I_LED = Desired LED current

---

## Example Calculation

For a red LED connected to an ESP32:

Supply voltage:

```
3.3 V
```

LED forward voltage:

```
2 V
```

Desired current:

```
10 mA = 0.01 A
```

Therefore:

```
R = (3.3 - 2) / 0.01

R = 130 Ω
```

A standard **220 Ω resistor** is commonly used for safety.

---

# LED Connection Modes

## 1. Series Connection

```
VCC
 |
LED
 |
LED
 |
Resistor
 |
GND
```

Characteristics:

* Same current flows through all LEDs.
* Supply voltage must be high enough.

---

## 2. Parallel Connection

```
        LED
       |
VCC----+----Resistor----GND
       |
       LED
```

Characteristics:

* Each LED receives the same voltage.
* Often requires separate resistors.

---

# Controlling an LED with ESP32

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

---

## Arduino Program: Blink LED

```cpp
const int led = 2;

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

# RGB LEDs

An RGB LED contains:

* Red LED
* Green LED
* Blue LED

By controlling the brightness of each color using PWM, millions of colors can be generated.

Applications:

* Smart lighting
* Displays
* Indicators
* Decorative IoT systems

---

# High-Power LEDs

Large LEDs require more current than a microcontroller GPIO can supply.

Examples:

* LED strips
* Room lighting
* Street lights

Control methods:

* MOSFET drivers
* LED driver ICs
* Relay modules

---

# Common LED Problems

## LED Does Not Glow

Possible causes:

* LED connected backwards.
* Incorrect GPIO pin.
* Missing resistor.
* Wrong program.

---

## LED is Too Dim

Causes:

* Resistor value too high.
* Low supply voltage.

---

## LED Burns Out

Cause:

* Excessive current.

Solution:

* Always use a current limiting resistor.

---

# Real-World IoT Applications

LEDs are used in:

* Smart bulbs
* Home automation systems
* Robot status indicators
* Alarm systems
* Industrial machines
* Wearable devices

---

# Summary

LEDs are simple but essential electronic components. Understanding polarity, current control, resistor selection, and GPIO programming is the foundation of embedded electronics and IoT development.
