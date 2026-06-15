# ⚙️ Motors and Actuators Guide

## Introduction

Motors convert electrical energy into mechanical movement. They allow IoT devices and robots to interact with the physical environment.

---

# Motor Classification

```
                 Motors
                    |
------------------------------------------------
|                    |                         |
DC Motor          Servo Motor             Stepper Motor
```

---

# 1. DC Motor

## Working Principle

A DC motor uses electromagnetic forces to create rotational motion.

Control:

- Speed → PWM.
- Direction → H-Bridge driver.

Applications:

- Robots.
- Fans.
- Pumps.

---

# DC Motor Driver

Example:

L298N Motor Driver

```
ESP32 PWM
    |
L298N
    |
DC Motor
```

---

# 2. Servo Motor

Provides precise angular control.

Typical rotation:

- 0° to 180°.

Control:

- PWM signal.

Applications:

- Robot arms.
- Door locks.
- Camera systems.

---

# 3. Stepper Motor

Moves in fixed angular steps.

Advantages:

- High precision.
- Accurate positioning.

Applications:

- 3D printers.
- CNC machines.
- Automated systems.

---

# Stepper Drivers

Common drivers:

- A4988.
- DRV8825.

---

# Motor Parameters

Important specifications:

- Voltage.
- Current.
- Torque.
- RPM.
- Efficiency.

---

# Motor Control Architecture

```
Microcontroller
       |
Motor Driver
       |
Motor
       |
Mechanical Motion
```

---

# Safety Considerations

Never connect large motors directly to microcontroller pins.

Use:

- Motor drivers.
- External power supplies.
- Flyback diodes.

---

# Applications

- Robots.
- Drones.
- Industrial automation.
- Smart appliances.

---

# Summary

Selecting the correct motor depends on speed, precision, torque, and power requirements of the application.