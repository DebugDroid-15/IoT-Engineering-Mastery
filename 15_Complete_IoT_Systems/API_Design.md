# 🌐 API Design for IoT Systems

## Introduction

An API (Application Programming Interface) allows IoT devices, cloud services, mobile applications, and dashboards to communicate with each other.

APIs act as bridges that exchange data and commands between different components of an IoT ecosystem.

---

# API Architecture

```
ESP32 Device
     |
HTTP/MQTT Request
     |
API Server
     |
Database
     |
Dashboard / Mobile App
```

---

# REST API Concept

REST (Representational State Transfer) is the most common architecture used in IoT web services.

REST APIs use HTTP methods to perform operations.

---

# HTTP Methods

## GET

Retrieves information.

Example:

```
GET /api/sensors
```

---

## POST

Sends new information.

Example:

```
POST /api/data
```

Sensor data:

```json
{
 "temperature": 27,
 "humidity": 60
}
```

---

## PUT

Updates existing information.

Example:

```
PUT /api/device/1
```

---

## DELETE

Removes information.

Example:

```
DELETE /api/device/1
```

---

# API Data Formats

## JSON

Most common IoT data format.

Example:

```json
{
 "Device_ID": "ESP32_001",
 "Temperature": 25,
 "Humidity": 58
}
```

---

## XML

Older format used in some enterprise systems.

---

# API Authentication

Methods include:

- API keys.
- OAuth tokens.
- JWT tokens.
- Digital certificates.

---

# API Workflow Example

```
ESP32 Reads Sensor
        |
Create JSON Data
        |
Send HTTP POST
        |
API Validates Request
        |
Store in Database
        |
Return Response
```

---

# Response Codes

| Code | Meaning |
|---|---|
| 200 | Success |
| 201 | Resource Created |
| 400 | Bad Request |
| 401 | Unauthorized |
| 404 | Not Found |
| 500 | Server Error |

---

# API Versioning

Professional APIs include versions.

Example:

```
/api/v1/temperature
```

Benefits:

- Supports future updates.
- Prevents compatibility issues.

---

# Real-Time APIs

Real-time communication can use:

- WebSockets.
- MQTT.
- Server-Sent Events (SSE).

---

# Security Practices

Use:

- HTTPS.
- Input validation.
- Rate limiting.
- Authentication.
- Access permissions.

---

# Designing a Good IoT API

A good API should be:

- Simple.
- Fast.
- Secure.
- Scalable.
- Well documented.

---

# Example Smart Home API

```
GET  /api/lights
POST /api/lights/on
POST /api/fan/off
GET  /api/temperature
```

---

# Best Practices

✔ Use meaningful endpoint names.

✔ Keep responses lightweight.

✔ Validate all incoming data.

✔ Document every API.

✔ Monitor API usage.

---

# Summary

APIs enable communication between IoT devices, databases, and user applications. Proper API design is essential for building professional, secure, and scalable IoT solutions.