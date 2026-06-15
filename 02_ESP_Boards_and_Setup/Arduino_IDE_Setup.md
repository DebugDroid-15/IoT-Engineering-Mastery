# 💻 Arduino IDE Setup for ESP32 and ESP8266

## Introduction

Arduino IDE is one of the easiest environments for programming ESP32 and ESP8266 boards. It provides a simple interface for writing, compiling, and uploading firmware.

---

# Step 1: Install Arduino IDE

1. Download Arduino IDE from the official Arduino website.
2. Install it on your operating system.
3. Launch the Arduino IDE.

---

# Step 2: Add ESP32 Board Support

Open:

```
File → Preferences
```

Find:

```
Additional Boards Manager URLs
```

Add the ESP32 package URL:

```
https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
```

---

# Step 3: Install ESP32 Package

Go to:

```
Tools → Board → Boards Manager
```

Search:

```
ESP32
```

Click:

```
Install
```

Now ESP32 boards will appear in the board selection menu.

---

# Step 4: Add ESP8266 Board Support

Add this URL in the same Preferences section:

```
https://arduino.esp8266.com/stable/package_esp8266com_index.json
```

---

# Step 5: Install ESP8266 Package

Open Board Manager.

Search:

```
ESP8266
```

Install the package.

---

# Step 6: Connect the Development Board

Connect your ESP board using a USB cable.

Select:

```
Tools → Port
```

Choose the correct COM port.

---

# Step 7: Select Board Type

Examples:

ESP32:

```
Tools → Board → ESP32 Arduino → ESP32 Dev Module
```

ESP8266:

```
Tools → Board → ESP8266 Boards → NodeMCU 1.0
```

---

# Step 8: Upload First Program

Example: Blink LED

```cpp
void setup()
{
  pinMode(2, OUTPUT);
}

void loop()
{
  digitalWrite(2, HIGH);
  delay(1000);

  digitalWrite(2, LOW);
  delay(1000);
}
```

Click the Upload button.

---

# Upload Process

```
Computer
    |
Arduino IDE
    |
USB Cable
    |
USB-to-UART Converter
    |
ESP32/ESP8266
    |
Flash Memory
```

---

# Common Problems

## Port Not Showing

Solutions:

* Install USB drivers.
* Change USB cable.
* Try another USB port.

---

## Upload Failed

Solutions:

* Press BOOT button while uploading.
* Check selected board.
* Reduce upload speed.

---

## Compilation Errors

Solutions:

* Check installed libraries.
* Update board packages.
* Verify code syntax.

---

# Summary

Arduino IDE provides a beginner-friendly way to program ESP32 and ESP8266. After installation of board packages and drivers, users can create IoT applications using C/C++ based Arduino code.
