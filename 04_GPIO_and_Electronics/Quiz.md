# 📝 Chapter 04 Quiz: GPIO and Electronics

## Overview

This assessment evaluates your understanding of GPIO operation, digital and analog signals, PWM, LEDs, buttons, resistors, and practical circuit design.

Difficulty Levels:

* 🟢 Level 1: Beginner MCQs (Fundamental Concepts)
* 🟡 Level 2: Intermediate Application-Based Questions
* 🔴 Level 3: Advanced Engineering Design Challenges

---

# 🟢 Level 1: Beginner MCQs

## Q1. What does GPIO stand for?

A. General Processor Input Output
B. General Purpose Input Output
C. Global Programming Interface Output
D. Graphical Peripheral Input Output

### ✅ Correct Answer:

**B. General Purpose Input Output**

### Explanation:

GPIO pins are programmable pins of a microcontroller that can be configured as inputs or outputs to interact with external electronic components.

---

## Q2. Which GPIO mode is used to read a push button?

A. Output Mode
B. Analog Output Mode
C. Input Mode
D. PWM Mode

### ✅ Correct Answer:

**C. Input Mode**

### Explanation:

Input mode allows the microcontroller to receive electrical signals from external devices such as buttons and sensors.

---

## Q3. An ESP32 GPIO pin normally operates at which logic voltage?

A. 1.2 V
B. 3.3 V
C. 5 V
D. 12 V

### ✅ Correct Answer:

**B. 3.3 V**

### Explanation:

ESP32 uses 3.3 V logic levels, and most GPIO pins are not 5 V tolerant.

---

## Q4. Which component is used to limit the current through an LED?

A. Capacitor
B. Inductor
C. Resistor
D. Transistor

### ✅ Correct Answer:

**C. Resistor**

### Explanation:

A resistor prevents excessive current that could damage the LED or microcontroller pin.

---

## Q5. Which function is commonly used in Arduino IDE to set a GPIO pin mode?

A. digitalRead()
B. digitalWrite()
C. pinMode()
D. analogRead()

### ✅ Correct Answer:

**C. pinMode()**

### Explanation:

The `pinMode()` function configures a pin as INPUT, OUTPUT, or INPUT_PULLUP.

---

## Q6. What does an ADC do?

A. Converts digital signals into mechanical movement
B. Converts analog signals into digital values
C. Amplifies current only
D. Stores program memory

### ✅ Correct Answer:

**B. Converts analog signals into digital values**

### Explanation:

ADC allows a microcontroller to measure continuously varying voltages from sensors.

---

## Q7. Increasing the PWM duty cycle generally causes:

A. Lower average output power
B. Higher average output power
C. Lower frequency
D. Higher resistance

### ✅ Correct Answer:

**B. Higher average output power**

### Explanation:

A higher duty cycle means the signal remains ON for a larger percentage of the time, increasing the average power delivered to the load.

---

## Q8. What is the purpose of a pull-up resistor?

A. Increase GPIO current capability
B. Keep an input pin at a default HIGH state
C. Increase voltage to 5 V
D. Generate PWM signals

### ✅ Correct Answer:

**B. Keep an input pin at a default HIGH state**

### Explanation:

A pull-up resistor prevents a GPIO input from floating by connecting it to a positive voltage when no other signal is present.

---

## Q9. Which of the following is an analog sensor?

A. Push button
B. LED
C. Potentiometer
D. Relay

### ✅ Correct Answer:

**C. Potentiometer**

### Explanation:

A potentiometer provides a continuously varying voltage that can be measured using an ADC.

---

## Q10. A DC motor should usually be controlled through a motor driver because:

A. The motor operates only on WiFi
B. GPIO pins provide unlimited current
C. GPIO pins cannot safely supply the required current
D. PWM cannot control motors

### ✅ Correct Answer:

**C. GPIO pins cannot safely supply the required current**

### Explanation:

Motors require more current than a microcontroller pin can provide, so a driver circuit is necessary.

---

# 🟡 Level 2: Application-Based Questions

---

## Q1. An LED connected to an ESP32 does not turn ON. What troubleshooting steps should you follow?

### Answer:

Check the following:

* Verify the LED polarity (anode and cathode).
* Ensure the resistor is connected properly.
* Confirm the correct GPIO pin number in the program.
* Verify that the GPIO pin is configured as OUTPUT.
* Check the power supply and wiring connections.
* Test the LED using a known working circuit.

---

## Q2. A push button connected to a GPIO gives random HIGH and LOW values even when untouched. Explain the problem and solution.

### Answer:

The GPIO input is floating because it has no defined voltage level.

Solutions:

* Use an external pull-up resistor.
* Use an external pull-down resistor.
* Enable the ESP32 internal pull-up resistor using `INPUT_PULLUP`.

This ensures stable and reliable button readings.

---

## Q3. A temperature sensor connected to an ADC pin gives unstable values. How can this be improved?

### Answer:

Possible improvements include:

* Add filtering capacitors.
* Keep analog wires short.
* Use proper grounding.
* Average multiple ADC readings in software.
* Protect the circuit from electrical noise.

---

## Q4. Why is PWM preferred over simply reducing voltage using a resistor for controlling motor speed?

### Answer:

PWM controls the average power supplied to the motor while maintaining efficient switching.

Advantages:

* Higher efficiency.
* Better torque at low speeds.
* Less heat generation.
* More precise speed control.

---

## Q5. You need to connect a 5 V sensor output to an ESP32 GPIO input. What precautions should be taken?

### Answer:

ESP32 GPIO pins use 3.3 V logic and may be damaged by 5 V signals.

Protection methods:

* Use a voltage divider.
* Use a logic level converter.
* Use a transistor or dedicated interface circuit.

---

# 🔴 Level 3: Advanced Engineering Design Problems

---

# Design Problem 1: Smart Automatic Street Light

## Problem Statement

Design a system that turns street lights ON automatically during darkness and OFF during daylight.

### Components:

* ESP32
* LDR sensor
* Resistors
* LED or relay-controlled lamp
* Power supply

---

### Architecture:

```
LDR Sensor
     |
Voltage Divider
     |
ESP32 ADC
     |
Decision Algorithm
     |
GPIO Output
     |
Relay / LED Light
```

---

### Design Considerations:

* Choose proper threshold values.
* Use hysteresis to avoid rapid switching.
* Protect outdoor electronics from environmental conditions.

---

# Design Problem 2: Smart Fan Speed Controller

## Objective:

Control fan speed according to temperature.

### System Design:

```
Temperature Sensor
        |
        ↓
     ESP32 ADC
        |
        ↓
Temperature Calculation
        |
        ↓
PWM Signal
        |
        ↓
Motor Driver
        |
        ↓
Fan
```

---

### Engineering Challenges:

* Noise filtering.
* Correct PWM frequency selection.
* Proper motor driver design.

---

# Design Problem 3: Battery-Powered IoT Button Device

## Objective:

Design a low-power wireless button for home automation.

### Components:

* ESP32
* Push button
* Battery
* WiFi/BLE communication

---

### Optimization Methods:

* Use GPIO interrupts instead of continuous polling.
* Use deep sleep mode.
* Reduce wireless transmission time.
* Optimize power management.

---

# Design Problem 4: RGB Smart Lighting System

## Objective:

Create an IoT-controlled RGB lighting system.

### Components:

* ESP32
* RGB LED strip
* MOSFET driver circuit
* Power supply
* Mobile application

---

### Working Principle:

* User selects a color from the app.
* ESP32 receives the command.
* PWM signals control Red, Green, and Blue channels.
* Different duty cycles produce different colors.

---

# Design Problem 5: Industrial Sensor Interface Module

## Objective:

Design a reliable sensor interface for a factory environment.

### Requirements:

* Read multiple analog and digital sensors.
* Handle electrical noise.
* Provide reliable communication.

---

### Engineering Solutions:

* Use filtering circuits.
* Add protection components.
* Implement proper grounding.
* Use shielded cables.
* Include fault detection software.

---

# 🏆 Chapter Completion Checklist

After completing Chapter 04, you should be able to:

✅ Configure GPIO pins as inputs and outputs.

✅ Read digital sensors and buttons.

✅ Control LEDs and actuators.

✅ Understand analog signals and ADC.

✅ Generate PWM signals.

✅ Select appropriate resistor values.

✅ Design pull-up and pull-down circuits.

✅ Interface electronic components with ESP32.

✅ Troubleshoot common hardware problems.

---

# 🚀 Next Chapter

Proceed to the next stage of IoT development:

## **Chapter 05: Sensors and Data Acquisition**

You will learn:

* Types of sensors.
* Sensor working principles.
* Analog and digital sensor interfacing.
* Calibration techniques.
* Environmental sensing.
* Real-world data collection systems.

---

# 🎉 Congratulations!

You have successfully completed the **GPIO and Electronics** chapter.

You now possess the essential electronic foundation required to build practical IoT systems using ESP32, ESP8266, Arduino, and Raspberry Pi.
