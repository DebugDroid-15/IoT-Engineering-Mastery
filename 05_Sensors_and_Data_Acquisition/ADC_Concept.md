# ADC_Concept.md

# 🔢 Analog-to-Digital Converter (ADC) Concept

## Introduction

Microcontrollers process digital information, but most sensors produce analog signals.

An Analog-to-Digital Converter (ADC) converts a continuously varying voltage into a digital number that the microcontroller can understand.

---

# ADC Working Principle

```
Analog Sensor
      ↓
Analog Voltage
      ↓
ADC
      ↓
Digital Value
      ↓
Microcontroller Processing
```

---

# Why ADC is Required

Examples of analog sensors:

* Temperature sensors
* Light sensors
* Gas sensors
* Potentiometers
* Pressure sensors

Without an ADC, a microcontroller cannot measure these changing voltages.

---

# ADC Resolution

Resolution determines the number of possible digital values.

Formula:

```
Levels = 2^n
```

Where n is the number of ADC bits.

Examples:

| Resolution | Values |
| ---------- | ------ |
| 8-bit      | 256    |
| 10-bit     | 1024   |
| 12-bit     | 4096   |

Higher resolution provides better measurement accuracy.

---

# ESP32 ADC

ESP32 includes a built-in ADC.

Typical specifications:

* Input Voltage: 0 V – 3.3 V
* Resolution: Up to 12-bit
* Maximum value: 4095

Example:

```
0 V       → 0
1.65 V    → ~2048
3.3 V     → 4095
```

---

# Reading ADC Using Arduino Code

```cpp
const int sensorPin = 34;

void setup()
{
    Serial.begin(115200);
}

void loop()
{
    int value = analogRead(sensorPin);

    Serial.println(value);

    delay(500);
}
```

---

# ADC Errors

## Noise

Random changes in readings due to electrical interference.

Solution:

* Use filtering.
* Average multiple readings.

---

## Quantization Error

Because analog values are converted into fixed digital steps, a small error always exists.

---

# ADC vs DAC

| Feature   | ADC                         | DAC                         |
| --------- | --------------------------- | --------------------------- |
| Full Form | Analog to Digital Converter | Digital to Analog Converter |
| Function  | Reads analog signals        | Generates analog signals    |
| Input     | Analog                      | Digital                     |
| Output    | Digital                     | Analog                      |

---

# IoT Applications

ADC is used in:

* Weather stations
* Environmental monitoring
* Smart agriculture
* Medical devices
* Industrial sensors

---

# Best Practices

* Keep analog wires short.
* Avoid noisy power sources.
* Use proper grounding.
* Calibrate sensors when required.

---

# Summary

ADC is one of the most important components in embedded systems because it creates a bridge between the analog physical world and the digital processing capabilities of microcontrollers.
