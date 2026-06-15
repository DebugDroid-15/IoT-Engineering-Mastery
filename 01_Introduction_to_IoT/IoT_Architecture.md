# 🏗 IoT Architecture

## Introduction

IoT architecture describes the complete structure that allows a physical device to collect data, process information, communicate through networks, and provide useful services to users.

A complete IoT system consists of multiple layers working together.

---

# Five-Layer IoT Architecture

```
+-------------------------+
|     Business Layer      |
+-------------------------+
|    Application Layer    |
+-------------------------+
|     Processing Layer    |
+-------------------------+
|     Network Layer       |
+-------------------------+
|     Perception Layer    |
+-------------------------+
```

---

# 1. Perception Layer (Sensing Layer)

This is the physical layer of the IoT system.

Functions:

* Collect data from the environment
* Identify physical objects
* Measure real-world parameters

Components:

* Sensors
* RFID tags
* Cameras
* GPS modules

Examples:

* A temperature sensor measuring room temperature.
* A camera capturing images for surveillance.

---

# 2. Network Layer

Responsible for transferring data between devices and cloud platforms.

Communication technologies:

* WiFi
* Bluetooth/BLE
* Zigbee
* LoRa
* 4G/5G

Functions:

* Data transmission
* Device connectivity
* Routing information

---

# 3. Processing Layer

Also called the middleware layer.

Responsibilities:

* Data storage
* Data analysis
* Artificial intelligence
* Decision-making

Technologies:

* Cloud servers
* Databases
* AI algorithms
* Edge computers

---

# 4. Application Layer

Provides services directly to users.

Examples:

* Smart home applications
* Healthcare monitoring
* Industrial control dashboards

Functions:

* Visualization
* Monitoring
* User interaction

---

# 5. Business Layer

The highest layer responsible for:

* Business models
* System management
* Data analytics
* Security policies
* Performance optimization

---

# IoT Data Flow

A typical data flow is:

```
Sensor
  ↓
Microcontroller
  ↓
WiFi / Bluetooth / Cellular
  ↓
Internet
  ↓
Cloud Server
  ↓
Database
  ↓
Web Dashboard / Mobile App
  ↓
User Decision
  ↓
Actuator
```

---

# IoT Architecture Models

## Three-Layer Model

```
Perception Layer
       ↓
Network Layer
       ↓
Application Layer
```

Simple IoT systems commonly use this model.

---

## Five-Layer Model

More suitable for large industrial systems because it includes processing and business management.

---

# Edge Computing in IoT

Traditional model:

```
Device → Cloud → Decision
```

Edge model:

```
Device → Edge Computer → Decision
             ↓
           Cloud
```

Advantages:

* Lower delay
* Reduced internet usage
* Improved privacy

---

# Security Considerations

Every layer requires security:

* Sensor authentication
* Secure communication
* Encryption
* Access control
* Secure cloud storage

---

# Summary

IoT architecture connects physical devices with digital systems through layers responsible for sensing, communication, processing, applications, and business intelligence.
