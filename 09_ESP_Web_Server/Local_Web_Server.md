# 🌐 ESP32 Local Web Server

## Introduction

An ESP32 can act as a miniature web server by hosting web pages directly from its memory. Any device connected to the same WiFi network can access the web page using the ESP32's IP address.

This allows users to create smart home control panels, sensor dashboards, and automation interfaces without requiring cloud services.

---

# What is a Web Server?

A web server is a system that receives HTTP requests from clients and sends back web pages or data.

Basic communication:

```
Smartphone / Computer
          |
          | HTTP Request
          ↓
       ESP32 Web Server
          |
          | HTTP Response
          ↓
     HTML Web Page
```

---

# How ESP32 Web Server Works

The process follows these steps:

1. ESP32 connects to WiFi.
2. ESP32 starts an HTTP server.
3. The server listens for incoming requests.
4. A browser sends a request.
5. ESP32 responds with an HTML page.

---

# ESP32 Web Server Architecture

```
Sensor / Relay
       |
       ↓
     ESP32
       |
       ↓
 WiFi Router
       |
       ↓
 Phone / Laptop Browser
```

---

# Required Libraries

For Arduino IDE:

```cpp
#include <WiFi.h>
#include <WebServer.h>
```

---

# Basic ESP32 Web Server Example

## Objective

Create a webpage displaying "Hello from ESP32".

### Code

```cpp
#include <WiFi.h>
#include <WebServer.h>

const char* ssid = "Your_WiFi_Name";
const char* password = "Your_Password";

WebServer server(80);

void handleRoot()
{
    server.send(200, "text/html",
    "<h1>Hello from ESP32</h1>");
}

void setup()
{
    Serial.begin(115200);

    WiFi.begin(ssid, password);

    while (WiFi.status() != WL_CONNECTED)
    {
        delay(500);
        Serial.print(".");
    }

    Serial.println(WiFi.localIP());

    server.on("/", handleRoot);

    server.begin();
}

void loop()
{
    server.handleClient();
}
```

---

# How to Test the Web Server

1. Upload the program to ESP32.
2. Open Serial Monitor.
3. Note the IP address displayed.
4. Open a web browser.
5. Enter:

```
http://ESP32_IP_Address
```

Example:

```
http://192.168.1.150
```

The browser displays:

```
Hello from ESP32
```

---

# Controlling Hardware Through Web Server

ESP32 webpages can control:

- LEDs
- Relays
- Motors
- Servo motors
- Home appliances

Example flow:

```
Button Click
      |
      ↓
HTTP Request
      |
      ↓
ESP32 GPIO
      |
      ↓
LED ON/OFF
```

---

# Advantages of Local Web Servers

- No internet required.
- Fast communication.
- Low latency.
- Better privacy.
- Simple implementation.

---

# Limitations

- Works only inside the local network.
- Limited by ESP32 memory.
- Not accessible globally without additional configuration.

---

# Common Problems

## Webpage not opening

Check:

- ESP32 and phone are on the same WiFi network.
- Correct IP address is entered.
- Web server has started successfully.

---

## ESP32 keeps disconnecting

Solutions:

- Use stable power supply.
- Improve WiFi signal.
- Add automatic reconnection code.

---

# Real-World Applications

- Smart home control panels.
- Robot control interfaces.
- Local sensor monitoring.
- Industrial machine control.

---

# Summary

The ESP32 web server allows developers to create wireless user interfaces that can monitor sensors and control hardware using a simple web browser.