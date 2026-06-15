# 💡 Project: LED Control Using ESP32 Web Server

## Objective

Create a webpage that allows users to turn an LED ON and OFF wirelessly using a browser.

---

# Components Required

- ESP32 Development Board
- LED
- 220 Ω Resistor
- Breadboard
- Jumper Wires
- WiFi Router

---

# System Architecture

```
Smartphone Browser
          |
       WiFi
          |
       ESP32
          |
       GPIO Pin
          |
         LED
```

---

# Working Principle

1. User opens ESP32 webpage.
2. User presses ON or OFF button.
3. Browser sends an HTTP request.
4. ESP32 processes the request.
5. GPIO output changes state.

---

# Web Interface

Buttons:

```
[ LED ON ]

[ LED OFF ]
```

---

# ESP32 Logic

```
URL /LEDON  → GPIO HIGH → LED ON

URL /LEDOFF → GPIO LOW  → LED OFF
```

---

# Possible Improvements

- Add LED status indicator.
- Add multiple appliance controls.
- Add password protection.
- Connect relays for real devices.
- Add mobile responsive design.

---

# Engineering Concepts Learned

- HTTP communication.
- GPIO control.
- Web server programming.
- HTML interface design.

---

# Summary

This project demonstrates how ESP32 can create a wireless control system using only a browser and a local WiFi network.