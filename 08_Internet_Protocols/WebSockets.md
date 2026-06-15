# WebSockets

## Introduction

WebSocket is a communication protocol that provides a persistent, two-way communication channel between a client and a server.

Unlike HTTP, which creates a new connection for every request, WebSocket keeps the connection open and allows continuous data exchange.

---

# WebSocket Communication Model

```
Browser / Mobile App
          ↕
     WebSocket Server
          ↕
        ESP32
```

The connection remains active until either side closes it.

---

# How WebSockets Work

### 1. Handshake

The client sends an HTTP request asking to upgrade the connection.

```
HTTP Request
      |
Upgrade to WebSocket
      |
WebSocket Connection
```

---

### 2. Real-Time Data Exchange

After connection:

```
Client ↔ Server
```

Both sides can send data at any time.

---

# WebSocket vs HTTP

| Feature           | HTTP             | WebSocket   |
| ----------------- | ---------------- | ----------- |
| Communication     | Request-Response | Full Duplex |
| Connection        | Temporary        | Persistent  |
| Latency           | Higher           | Lower       |
| Real-Time Updates | Difficult        | Excellent   |
| Overhead          | Higher           | Lower       |

---

# WebSocket in IoT

Architecture:

```
Sensor
 |
ESP32
 |
WebSocket Server
 |
Web Browser Dashboard
```

The dashboard can receive live updates without refreshing the webpage.

---

# Applications

* Real-time dashboards
* Live sensor monitoring
* Smart home control panels
* Robotics control
* Online gaming
* Industrial monitoring

---

# Advantages

* Very low latency.
* Continuous communication.
* Reduced network overhead.
* Supports real-time applications.

---

# Limitations

* Requires a persistent connection.
* More memory usage than simple HTTP requests.

---

# Security

Secure WebSockets use:

```
WSS (WebSocket Secure)
```

which encrypts data using TLS.

---

# Real-World Example

A smart factory dashboard receives:

* Temperature updates.
* Machine status.
* Alerts.

Instantly through WebSocket communication.

---

# Summary

WebSocket is an excellent protocol for IoT applications requiring fast, real-time, bidirectional communication between devices and users.
