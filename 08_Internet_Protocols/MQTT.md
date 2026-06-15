# MQTT (Message Queuing Telemetry Transport)

## Introduction

MQTT is a lightweight messaging protocol designed for IoT devices with limited processing power, memory, and network bandwidth.

It uses a **Publish-Subscribe communication model**, where devices exchange messages through a central server called a **broker**.

MQTT is one of the most widely used protocols in cloud-based IoT systems.

---

# Why MQTT is Used in IoT

Advantages:

* Low bandwidth consumption
* Small packet size
* Reliable communication
* Supports thousands of devices
* Works well on unstable networks
* Suitable for battery-powered devices

---

# MQTT Communication Architecture

```
       Publisher
           |
           |
        MQTT Broker
           |
           |
       Subscriber
```

Example:

```
Temperature Sensor (Publisher)
             |
             |
          Broker
             |
             |
      Mobile Dashboard (Subscriber)
```

---

# Main Components of MQTT

## 1. Broker

The broker manages all communication between devices.

Responsibilities:

* Receives messages
* Filters messages by topic
* Sends messages to subscribers

Examples:

* Mosquitto
* HiveMQ
* EMQX

---

## 2. Publisher

A device that sends data to a topic.

Example:

```
ESP32 publishes temperature data
```

---

## 3. Subscriber

A device or application that receives data from a topic.

Example:

```
Mobile app subscribes to temperature updates
```

---

# MQTT Topics

Topics are channels used to organize messages.

Example:

```
home/living_room/temperature
```

Data:

```
28°C
```

A subscriber listening to this topic receives the value.

---

# Quality of Service (QoS)

MQTT provides three QoS levels.

## QoS 0 — At Most Once

* Fastest method.
* No delivery guarantee.

Example:

* Sensor data sent every second.

---

## QoS 1 — At Least Once

* Message is guaranteed to arrive.
* Duplicate messages are possible.

---

## QoS 2 — Exactly Once

* Highest reliability.
* More communication overhead.

Used in critical systems.

---

# MQTT Ports

| Port | Usage                   |
| ---- | ----------------------- |
| 1883 | MQTT without encryption |
| 8883 | MQTT over TLS/SSL       |

---

# MQTT Data Flow in IoT

```
Sensor
  |
ESP32
  |
WiFi
  |
MQTT Broker
  |
Cloud Dashboard
  |
User
```

---

# ESP32 MQTT Workflow

1. Connect ESP32 to WiFi.
2. Connect to MQTT broker.
3. Publish sensor data.
4. Subscribe to command topics.
5. Process incoming messages.

---

# Security in MQTT

Methods:

* Username and password authentication.
* TLS/SSL encryption.
* Access control lists.
* Secure certificates.

---

# Advantages of MQTT

* Low power consumption.
* Real-time communication.
* Efficient bandwidth usage.
* Supports many devices.

---

# Limitations

* Requires a broker.
* Not suitable for transferring large files.

---

# Real-World Applications

* Smart homes
* Industrial IoT
* Agriculture monitoring
* Vehicle tracking
* Energy management

---

# Summary

MQTT is the preferred communication protocol for IoT systems because of its lightweight design, reliability, and efficient publish-subscribe architecture.
