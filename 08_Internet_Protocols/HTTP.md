# 🌍 HTTP (HyperText Transfer Protocol)

## Introduction

HTTP is an application-layer protocol used for communication between clients and servers on the World Wide Web.

In IoT systems, HTTP allows devices like ESP32 to send data to servers and request information from cloud services.

---

# HTTP Communication Model

HTTP follows a client-server architecture.

```
ESP32 (Client)
       |
   HTTP Request
       |
Cloud Server
       |
  HTTP Response
       |
ESP32
```

---

# HTTP Request Methods

## GET

Used to retrieve information.

Example:

```
GET /temperature
```

Application:

* Reading sensor data from a server.
* Fetching configuration.

---

## POST

Used to send data.

Example:

```
POST /sensor_data
```

Application:

* Uploading temperature and humidity values.

---

## PUT

Updates existing information.

---

## DELETE

Removes information from a server.

---

# HTTP Message Structure

## Request

Contains:

* Method
* URL
* Headers
* Body (optional)

Example:

```
POST /data HTTP/1.1

Temperature = 25°C
Humidity = 60%
```

---

## Response

Contains:

* Status code.
* Headers.
* Data.

Example:

```
HTTP/1.1 200 OK

Data Received Successfully
```

---

# HTTP Status Codes

| Code | Meaning            |
| ---- | ------------------ |
| 200  | Successful request |
| 201  | Resource created   |
| 400  | Bad request        |
| 401  | Unauthorized       |
| 404  | Resource not found |
| 500  | Server error       |

---

# HTTP in ESP32

Typical workflow:

```
Sensor
   |
ESP32
   |
WiFi
   |
HTTP Request
   |
Cloud API
   |
Database
   |
Dashboard
```

---

# REST API Concept

REST APIs use HTTP methods to exchange data.

Example:

```
GET /api/sensors

POST /api/temperature
```

REST APIs are commonly used with:

* Firebase
* AWS IoT
* Custom cloud servers

---

# HTTP vs HTTPS

## HTTP

* Data sent in plain text.
* No encryption.

Port:

```
80
```

---

## HTTPS

Uses SSL/TLS encryption.

Advantages:

* Secure communication.
* Prevents data interception.

Port:

```
443
```

---

# Advantages of HTTP

* Simple implementation.
* Supported by almost every server.
* Easy integration with web services.

---

# Limitations of HTTP

* Higher overhead.
* Not ideal for continuous real-time communication.
* More power consumption for IoT devices.

---

# Common Problems

## Server Not Responding

Check:

* URL correctness.
* Internet connection.
* Server availability.

---

## Unauthorized Error

Possible causes:

* Missing API key.
* Invalid authentication token.

---

# Real-World Applications

* Smart home dashboards.
* Weather data upload.
* Mobile applications.
* Cloud databases.
* Device configuration.

---

# Summary

HTTP is one of the most important protocols for cloud-connected IoT systems. It provides a simple client-server communication model for sending and receiving data between devices and internet services.
