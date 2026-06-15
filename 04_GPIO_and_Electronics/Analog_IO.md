# 🌡️ Analog Input and Output (Analog I/O)

## Introduction

The real world is mostly analog. Physical quantities such as temperature, light intensity, pressure, sound, and humidity change continuously over time.

Unlike digital signals that have only two states (HIGH or LOW), analog signals can have an infinite number of values within a range.

Microcontrollers use **Analog-to-Digital Converters (ADC)** and **Digital-to-Analog Converters (DAC)** to interact with analog signals.

---

# Digital vs Analog Signals

## Digital Signal

A digital signal has discrete states.

Example:

```
HIGH  ────────
              |
LOW  ─────────
       Time →
```

Properties:

* Only two levels (0 and 1)
* More resistant to noise
* Easier to process

---

## Analog Signal

An analog signal changes continuously.

Example:

```
Voltage
  |
  |      /\
  |     /  \
  |    /    \
  |___/______\____ Time →
```

Properties:

* Infinite possible values
* Represents real-world phenomena
* More sensitive to electrical noise

---

# Analog-to-Digital Converter (ADC)

## What is ADC?

An ADC converts a continuously varying analog voltage into a digital number that a microcontroller can process.

### Basic Process

```
Analog Sensor
      |
      ▼
   ADC Converter
      |
      ▼
Digital Value
      |
      ▼
Microcontroller
```

---

# ADC Resolution

Resolution determines how many different digital values the ADC can represent.

Formula:

```
Number of levels = 2^n
```

Where **n** is the number of bits.

Examples:

| ADC Resolution | Number of Levels |
| -------------- | ---------------- |
| 8-bit          | 256              |
| 10-bit         | 1024             |
| 12-bit         | 4096             |
| 16-bit         | 65536            |

Higher resolution provides more accurate measurements.

---

# ADC Voltage Range

For an ESP32:

* ADC Input Voltage: 0 V to 3.3 V
* Resolution: up to 12-bit

Example:

```
0 V       → 0
1.65 V    → ~2048
3.3 V     → 4095
```

---

# Reading Analog Values (ESP32 Example)

```cpp
int sensorPin = 34;
int sensorValue = 0;

void setup()
{
    Serial.begin(115200);
}

void loop()
{
    sensorValue = analogRead(sensorPin);

    Serial.print("ADC Value: ");
    Serial.println(sensorValue);

    delay(500);
}
```

---

# Common Analog Sensors

## Temperature Sensor

Measures temperature.

Examples:

* LM35
* Thermistor

---

## Light Sensor

Measures light intensity.

Examples:

* LDR (Light Dependent Resistor)

---

## Gas Sensor

Measures concentration of gases.

Examples:

* MQ series sensors

---

## Potentiometer

A variable resistor that provides adjustable voltage.

Applications:

* Volume control
* Brightness adjustment
* Position sensing

---

# Digital-to-Analog Converter (DAC)

A DAC converts digital values back into analog voltages.

Process:

```
Microcontroller
       |
       ▼
      DAC
       |
       ▼
Analog Voltage
```

---

## ESP32 DAC

ESP32 contains built-in DAC channels that can generate analog output voltages.

Applications:

* Audio generation
* Signal generation
* Analog control systems

---

# Noise in Analog Systems

Analog signals are vulnerable to interference.

Sources of noise:

* Electrical motors
* Wireless signals
* Poor grounding
* Long wires

---

# Reducing Analog Noise

Methods:

* Use shielded cables.
* Add filtering capacitors.
* Keep wires short.
* Use proper grounding.
* Average multiple ADC readings.

---

# Real-World Applications

## Smart Agriculture

Sensors measure:

* Soil moisture
* Temperature
* Light levels

The microcontroller converts these analog values into digital data for decision-making.

---

## Healthcare Devices

Analog sensors monitor:

* Heart rate
* Body temperature
* Bioelectric signals

---

# Common Problems and Solutions

| Problem            | Cause                  | Solution            |
| ------------------ | ---------------------- | ------------------- |
| Random readings    | Electrical noise       | Add filtering       |
| Incorrect voltage  | Wrong reference        | Check ADC range     |
| Saturation         | Input voltage too high | Use voltage divider |
| Fluctuating values | Sensor instability     | Average readings    |

---

# Summary

Analog I/O allows microcontrollers to interact with continuously changing physical quantities. ADC converts real-world voltages into digital values, while DAC converts digital information into analog signals.

Understanding analog electronics is essential for designing accurate and reliable IoT systems.
