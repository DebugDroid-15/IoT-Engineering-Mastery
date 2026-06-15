# 📡 UART (Universal Asynchronous Receiver Transmitter)

## Introduction

UART (Universal Asynchronous Receiver Transmitter) is one of the simplest and most widely used serial communication protocols in embedded systems.

It allows two devices to exchange data by transmitting bits one after another over dedicated communication lines.

UART is asynchronous, meaning it does not require a separate clock signal. Both devices must agree on a common communication speed known as the **baud rate**.

---

# Why UART is Used

UART provides a simple way for microcontrollers to communicate with:

* GPS modules
* GSM modules
* Bluetooth modules
* Computers
* Debugging terminals
* Other microcontrollers

---

# UART Communication Architecture

A basic UART communication system consists of:

```
     Device A                         Device B
+---------------+              +---------------+
| UART TX       | ------------>| UART RX       |
| UART RX       |<-------------| UART TX       |
| Ground        |--------------| Ground        |
+---------------+              +---------------+
```

---

# UART Pins

## TX (Transmit)

Responsible for sending data from a device.

Example:

```
ESP32 TX  --->  Sensor RX
```

---

## RX (Receive)

Responsible for receiving incoming data.

Example:

```
ESP32 RX  <---  Sensor TX
```

---

## Ground (GND)

Both devices must share a common ground reference.

---

# UART Data Frame

A UART message is transmitted in a specific frame format.

```
Idle  Start  Data Bits   Optional   Stop
HIGH   LOW    8 bits     Parity     HIGH
        |        |          |          |
        V        V          V          V

       0     10101010      1          1
```

---

# Components of UART Frame

## 1. Start Bit

* Indicates the beginning of data transmission.
* Always LOW.

---

## 2. Data Bits

* Actual information being transmitted.
* Usually 8 bits.

Example:

```
Character A = 01000001
```

---

## 3. Parity Bit

Optional error detection bit.

Types:

* Even parity
* Odd parity

---

## 4. Stop Bit

Indicates the end of the data frame.

Usually one or two HIGH bits.

---

# Baud Rate

Baud rate represents the number of signal changes transmitted every second.

Common baud rates:

| Baud Rate | Application        |
| --------- | ------------------ |
| 9600      | Sensors, GPS       |
| 115200    | ESP32 debugging    |
| 1 Mbps+   | High-speed devices |

Both communicating devices must use the same baud rate.

---

# Full-Duplex Communication

UART allows simultaneous sending and receiving of data.

```
ESP32 TX ----------> Module RX

ESP32 RX <---------- Module TX
```

This is known as full-duplex communication.

---

# UART in ESP32

ESP32 contains multiple hardware UART interfaces.

Typical UART pins:

| UART  | TX Pin       | RX Pin       |
| ----- | ------------ | ------------ |
| UART0 | GPIO1        | GPIO3        |
| UART1 | Configurable | Configurable |
| UART2 | Configurable | Configurable |

UART0 is commonly used for programming and Serial Monitor communication.

---

# Arduino ESP32 UART Example

## Sending Data

```cpp
void setup()
{
    Serial.begin(115200);
}

void loop()
{
    Serial.println("Hello from ESP32 UART");
    delay(1000);
}
```

---

## Communicating with a Second UART Device

```cpp
HardwareSerial MySerial(2);

void setup()
{
    MySerial.begin(9600, SERIAL_8N1, 16, 17);
}

void loop()
{
    MySerial.println("Data to sensor");
    delay(1000);
}
```

---

# Advantages of UART

* Simple hardware
* Only two communication lines
* Full-duplex communication
* Low software complexity
* Widely supported

---

# Limitations of UART

* Only two devices communicate directly.
* No addressing mechanism.
* Short communication distance.
* Lower speed compared with SPI.

---

# Common UART Problems

## No Data Received

Possible causes:

* TX/RX connections reversed.
* Wrong baud rate.
* Missing common ground.

---

## Garbled Characters

Cause:

Baud rate mismatch.

Solution:

Configure both devices with the same baud rate.

---

# Real-World Applications

* GPS trackers
* GSM IoT devices
* Bluetooth communication
* Serial debugging
* Industrial controllers

---

# Summary

UART is a simple and reliable communication protocol that allows two devices to exchange data asynchronously. It is widely used in embedded systems for debugging, sensors, and communication modules.
