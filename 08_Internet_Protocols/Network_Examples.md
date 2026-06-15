# Network Communication Examples

## Example 1: HTTP Sensor Upload

### System

```
Temperature Sensor
        |
      ESP32
        |
     HTTP POST
        |
      Cloud API
        |
     Database
```

Purpose:

Upload environmental data periodically to a cloud service.

---

# Example 2: MQTT Smart Home

### Architecture

```
          Mobile App
               |
               |
          MQTT Broker
          /          \
        ESP32       ESP32
     (Sensor)      (Light)
```

Operation:

* Sensor ESP32 publishes temperature.
* Light controller subscribes to commands.
* Mobile app controls devices remotely.

---

# Example 3: WebSocket Real-Time Dashboard

### System

```
Sensor
  |
ESP32
  |
WebSocket Server
  |
Web Dashboard
```

Features:

* Live graphs.
* Instant notifications.
* No page refresh required.

---

# Example 4: Hybrid IoT Architecture

Modern IoT systems often combine protocols.

```
Sensors
   |
ESP32
   |
-------------------------
|            |           |
MQTT       HTTP      WebSocket
|            |           |
Cloud      REST API  Dashboard
```

---

# Choosing the Right Protocol

| Requirement                | Best Protocol |
| -------------------------- | ------------- |
| Cloud API communication    | HTTP          |
| Low-power IoT devices      | MQTT          |
| Real-time dashboard        | WebSocket     |
| Device-to-device messaging | MQTT          |
| Configuration requests     | HTTP          |
| Live control systems       | WebSocket     |

---

# Engineering Design Example

## Smart Greenhouse Network

### Components

* ESP32
* Temperature sensor
* Humidity sensor
* Water pump
* Cloud server
* Mobile application

### Communication Design

Sensor Data:

```
ESP32 → MQTT Broker → Cloud
```

User Commands:

```
Mobile App → MQTT → ESP32
```

Real-Time Dashboard:

```
ESP32 → WebSocket → Browser
```

---

# Troubleshooting Guide

| Problem               | Possible Cause       | Solution                   |
| --------------------- | -------------------- | -------------------------- |
| MQTT not connecting   | Wrong broker address | Check server and port      |
| HTTP error 404        | Invalid URL          | Verify API endpoint        |
| WebSocket disconnects | Network instability  | Add automatic reconnection |
| Slow response         | High latency         | Optimize network design    |

---

# Best Practices

* Use HTTPS instead of HTTP for sensitive data.
* Use MQTT TLS encryption.
* Implement automatic reconnection.
* Minimize unnecessary data transmission.
* Authenticate users and devices.

---

# Chapter Summary

By mastering TCP/IP, HTTP, MQTT, and WebSockets, you can design professional IoT systems that communicate with cloud platforms, mobile applications, and real-time dashboards.

You can now build:

* Smart home systems.
* Industrial monitoring networks.
* Remote agriculture systems.
* Real-time IoT dashboards.
* Multi-device IoT ecosystems.
