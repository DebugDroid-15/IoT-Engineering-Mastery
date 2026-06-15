# 📊 ESP32 Sensor Dashboard

## Introduction

A sensor dashboard is a graphical user interface (GUI) that displays real-time information collected from sensors connected to an ESP32.

Instead of reading values from the Serial Monitor, users can view sensor data through a smartphone, tablet, or computer browser.

---

# Dashboard Architecture

```
Temperature Sensor
        |
Humidity Sensor
        |
        ↓
      ESP32
        |
        ↓
  WiFi Web Server
        |
        ↓
 Browser Dashboard
```

---

# Information Displayed on Dashboard

Common IoT dashboards display:

- 🌡 Temperature
- 💧 Humidity
- 💡 Light intensity
- 🚶 Motion status
- 🔋 Battery level
- 📶 WiFi signal strength
- ⚠ Alarm notifications

---

# Basic HTML Dashboard Example

```html
<!DOCTYPE html>
<html>

<head>
<style>

body {
    background-color: #1e1e1e;
    color: white;
    text-align: center;
    font-family: Arial;
}

.card {
    background: #333;
    margin: 20px;
    padding: 20px;
    border-radius: 15px;
}

</style>
</head>

<body>

<h1>ESP32 Sensor Dashboard</h1>

<div class="card">
<h2>Temperature</h2>
<p>25°C</p>
</div>

<div class="card">
<h2>Humidity</h2>
<p>60%</p>
</div>

</body>

</html>
```

---

# Real-Time Data Updating Methods

## 1. Automatic Page Refresh

The webpage reloads after a fixed time interval.

Example:

```html
<meta http-equiv="refresh" content="5">
```

Refreshes every 5 seconds.

---

## 2. AJAX Requests

AJAX allows the webpage to request new data without refreshing.

Advantages:

- Faster updates.
- Better user experience.
- Lower bandwidth usage.

---

## 3. WebSockets

Provides continuous two-way communication.

Best for:

- Live graphs.
- Robot control.
- Industrial dashboards.

---

# Sensor Data Flow

```
Sensor Reading
       |
       ↓
ESP32 ADC/Digital Input
       |
       ↓
Processing
       |
       ↓
HTML Page
       |
       ↓
User Browser
```

---

# Dashboard Design Tips

A professional dashboard should include:

- Large readable values.
- Color indicators.
- Device status.
- Graphs and charts.
- Mobile-friendly design.

---

# Example Status Indicators

```
Green   → Device Working
Yellow  → Warning
Red     → Critical Condition
```

---

# Security Considerations

Protect dashboards using:

- WiFi passwords.
- User authentication.
- HTTPS encryption.
- Secure APIs.

---

# Real-World Applications

- Smart home monitoring.
- Weather stations.
- Industrial monitoring.
- Agriculture systems.
- Healthcare devices.

---

# Summary

ESP32 dashboards convert raw sensor information into an easy-to-understand interface, allowing users to monitor and control IoT devices from anywhere within the network.