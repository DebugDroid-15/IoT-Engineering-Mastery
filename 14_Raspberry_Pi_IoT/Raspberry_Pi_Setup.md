# 🥧 Raspberry Pi Setup for IoT Development

## Introduction

Raspberry Pi is a single-board computer that combines the capabilities of a traditional computer with the ability to interface with sensors, cameras, and electronic modules.

Unlike microcontrollers such as ESP32, Raspberry Pi can run a complete operating system, perform complex computations, run AI models, and manage multiple IoT devices.

---

# Raspberry Pi Models

Popular Raspberry Pi boards include:

- Raspberry Pi Zero
- Raspberry Pi 3
- Raspberry Pi 4
- Raspberry Pi 5
- Raspberry Pi Compute Module

---

# Hardware Components Required

For a basic Raspberry Pi IoT setup:

- Raspberry Pi board
- MicroSD card (16 GB or higher recommended)
- Power adapter
- HDMI display
- USB keyboard and mouse
- WiFi or Ethernet connection
- Sensors and GPIO modules

---

# Raspberry Pi Hardware Architecture

```
               Raspberry Pi
                     |
------------------------------------------------
|              |             |                  |
CPU          RAM           Storage             GPIO
 |             |               |                 |
Processing  Temporary       MicroSD          Sensors &
             Memory          Card             Actuators
```

---

# Installing Raspberry Pi OS

## Step 1: Download Raspberry Pi Imager

Use the Raspberry Pi Imager software to install the operating system on the SD card.

---

## Step 2: Select Operating System

Common choices:

- Raspberry Pi OS
- Ubuntu
- Other Linux distributions

---

## Step 3: Configure Settings

Before writing the OS:

- Set username and password.
- Configure WiFi.
- Enable SSH.
- Choose system language.

---

## Step 4: Write OS to SD Card

Insert the microSD card into the computer and flash the operating system.

---

## Step 5: First Boot

Insert the SD card into Raspberry Pi and power it ON.

The operating system will complete the initial setup.

---

# Connecting to Raspberry Pi

## Using Monitor

Connect:

```
HDMI Monitor
      |
 Raspberry Pi
      |
Keyboard + Mouse
```

---

## Headless Setup

Operate Raspberry Pi remotely:

```
Laptop
  |
 SSH
  |
 WiFi Network
  |
 Raspberry Pi
```

---

# Enabling Interfaces

Open configuration settings and enable:

- SSH for remote terminal access.
- I2C for sensor communication.
- SPI for high-speed modules.
- Camera interface.
- Serial communication.

---

# Updating the System

Use the following commands:

```bash
sudo apt update
sudo apt upgrade
```

This updates installed packages.

---

# Installing Development Tools

Common packages:

```bash
sudo apt install python3
sudo apt install python3-pip
sudo apt install git
```

---

# GPIO Overview

Raspberry Pi provides GPIO pins for interacting with electronics.

GPIO can be used for:

- LEDs
- Buttons
- Sensors
- Motors
- Displays

Example:

```
GPIO Pin
    |
    |
 LED + Resistor
```

---

# Raspberry Pi vs ESP32

| Feature | Raspberry Pi | ESP32 |
|---|---|---|
| Type | Single-board computer | Microcontroller |
| Operating System | Linux | No full OS |
| Processing Power | High | Medium |
| AI Capability | Good | Limited |
| Power Consumption | Higher | Very Low |
| Real-Time Control | Limited | Excellent |
| Networking | WiFi, Ethernet, Bluetooth | WiFi, Bluetooth |

---

# Common Problems

## Raspberry Pi Not Booting

Check:

- SD card image.
- Power supply.
- SD card connection.

---

## Unable to Connect Using SSH

Check:

- SSH enabled.
- Correct IP address.
- Network connection.

---

# Real-World IoT Applications

- Edge AI devices.
- Security camera systems.
- Smart home hubs.
- Industrial gateways.
- Robotics controllers.

---

# Best Practices

✔ Use high-quality power supplies.

✔ Keep the OS updated.

✔ Use SSH keys instead of passwords.

✔ Back up important project files.

---

# Summary

Raspberry Pi provides a powerful platform for advanced IoT applications requiring Linux, networking, AI processing, and complex software systems.