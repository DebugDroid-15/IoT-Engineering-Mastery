# 📡 UART Communication Examples

## Introduction

UART is one of the most commonly used communication protocols in IoT systems. It is used for debugging, communication with GPS modules, GSM modules, Bluetooth modules, and communication between microcontrollers.

This section contains practical ESP32 UART examples.

---

# Example 1: Serial Monitor Communication

## Objective

Send text data from ESP32 to a computer using the USB UART interface.

## Hardware

* ESP32 Development Board
* USB Cable
* Arduino IDE Serial Monitor

## Arduino Code

```cpp
void setup()
{
    Serial.begin(115200);
}

void loop()
{
    Serial.println("Hello from ESP32 UART!");
    delay(1000);
}
```

## Expected Output

```
Hello from ESP32 UART!
Hello from ESP32 UART!
Hello from ESP32 UART!
```

---

# Example 2: Receiving Data from Serial Monitor

## Objective

Allow a user to type commands and send them to ESP32.

## Code

```cpp
void setup()
{
    Serial.begin(115200);
}

void loop()
{
    if(Serial.available())
    {
        String message = Serial.readString();

        Serial.print("Received: ");
        Serial.println(message);
    }
}
```

---

# Example 3: UART Communication Between Two ESP32 Boards

## Connection

```
ESP32 #1              ESP32 #2

TX GPIO17 ---------- RX GPIO16

RX GPIO16 ---------- TX GPIO17

GND ---------------- GND
```

---

## Transmitter Code

```cpp
HardwareSerial UART(2);

void setup()
{
    UART.begin(9600, SERIAL_8N1, 16, 17);
}

void loop()
{
    UART.println("Temperature = 25°C");
    delay(1000);
}
```

---

## Receiver Code

```cpp
HardwareSerial UART(2);

void setup()
{
    Serial.begin(115200);
    UART.begin(9600, SERIAL_8N1, 16, 17);
}

void loop()
{
    if(UART.available())
    {
        String data = UART.readString();

        Serial.println(data);
    }
}
```

---

# Example 4: GPS Module Communication

## Components

* ESP32
* NEO-6M GPS Module

## Working

The GPS continuously sends NMEA data strings over UART.

Example output:

```
$GPGGA,123456,2234.56,N,07234.56,E...
```

The ESP32 reads these strings and extracts:

* Latitude
* Longitude
* Time
* Altitude

---

# Common UART Issues

| Problem               | Solution                    |
| --------------------- | --------------------------- |
| No data               | Check TX-RX connections     |
| Random symbols        | Verify baud rate            |
| Module not responding | Check power supply          |
| Missing data          | Use correct serial settings |

---

# Summary

UART is simple and ideal for point-to-point communication. It is heavily used for debugging and connecting modules like GPS, GSM, and Bluetooth devices.
