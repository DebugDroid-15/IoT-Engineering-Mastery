# 🌐 TCP/IP Protocol Suite

## Introduction

The TCP/IP (Transmission Control Protocol / Internet Protocol) suite is the foundation of modern internet communication. Every IoT device that communicates over the internet, including ESP32 and Raspberry Pi systems, uses TCP/IP protocols.

TCP/IP defines how data is packaged, addressed, transmitted, routed, and received between devices connected to a network.

---

# Why TCP/IP is Important in IoT

TCP/IP allows IoT devices to:

* Connect to the internet.
* Communicate with cloud servers.
* Send sensor data.
* Receive remote commands.
* Access web APIs.
* Exchange information with mobile applications.

---

# TCP/IP Communication Architecture

A typical IoT network follows:

```
Sensor
   |
ESP32
   |
WiFi Router
   |
Internet
   |
Cloud Server
   |
Mobile Application
```

---

# TCP/IP Model

The TCP/IP model consists of four layers.

## 1. Application Layer

Responsible for user-level communication.

Examples:

* HTTP
* MQTT
* WebSockets
* FTP
* DNS

Functions:

* Data formatting.
* Service communication.
* User interaction.

---

## 2. Transport Layer

Provides communication between devices.

Main protocols:

### TCP (Transmission Control Protocol)

Features:

* Connection-oriented.
* Reliable communication.
* Error checking.
* Data retransmission.
* Ordered data delivery.

Used for:

* Web browsing.
* File transfer.
* Cloud communication.

---

### UDP (User Datagram Protocol)

Features:

* Connectionless.
* Faster than TCP.
* Lower overhead.
* No guaranteed delivery.

Used for:

* Real-time applications.
* Video streaming.
* Gaming.
* Some IoT devices.

---

## 3. Internet Layer

Responsible for addressing and routing data.

Main protocol:

### IP (Internet Protocol)

Functions:

* Provides device addresses.
* Determines packet routes.
* Transfers packets between networks.

Example:

```
ESP32 IP Address:
192.168.1.100
```

---

## 4. Network Access Layer

Responsible for physical communication.

Examples:

* WiFi
* Ethernet
* Cellular networks

---

# Data Encapsulation Process

When data travels through the network:

```
Application Data
        |
        ↓
TCP/UDP Segment
        |
        ↓
IP Packet
        |
        ↓
WiFi Frame
        |
        ↓
Transmission
```

---

# TCP Three-Way Handshake

Before TCP communication starts:

```
Client          Server

 SYN  -------->

      <-------- SYN + ACK

 ACK  -------->
```

After this process, a reliable connection is established.

---

# TCP vs UDP

| Feature        | TCP        | UDP                       |
| -------------- | ---------- | ------------------------- |
| Connection     | Required   | Not required              |
| Reliability    | High       | Low                       |
| Speed          | Slower     | Faster                    |
| Error Checking | Yes        | Basic                     |
| Data Order     | Maintained | Not guaranteed            |
| IoT Usage      | MQTT, HTTP | Streaming, real-time data |

---

# Common IoT Network Terms

## IP Address

A unique identifier assigned to a device on a network.

Example:

```
192.168.1.10
```

---

## Port Number

A communication endpoint used by applications.

Examples:

| Service     | Port |
| ----------- | ---- |
| HTTP        | 80   |
| HTTPS       | 443  |
| MQTT        | 1883 |
| Secure MQTT | 8883 |

---

## DNS

Domain Name System converts domain names into IP addresses.

Example:

```
example.com → 192.168.1.x
```

---

# IoT Example

A smart weather station works as follows:

```
Temperature Sensor
        |
      ESP32
        |
     WiFi
        |
   TCP/IP Stack
        |
   MQTT/HTTP
        |
 Cloud Dashboard
```

---

# Advantages of TCP/IP

* Global internet compatibility.
* Reliable communication.
* Supports many protocols.
* Scalable for billions of devices.

---

# Common Problems

## Device Cannot Connect

Check:

* WiFi connection.
* IP address.
* Router configuration.
* Firewall settings.

---

## Data Loss

Possible causes:

* Weak network.
* Server problems.
* Protocol errors.

---

# Summary

TCP/IP is the backbone of internet-based IoT systems. It enables devices to communicate across local networks and the global internet using a structured set of communication layers.