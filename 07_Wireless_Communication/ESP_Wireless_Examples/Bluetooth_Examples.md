# 🔵 Bluetooth Examples for ESP32

## Example 1: Bluetooth Serial Communication

```cpp
#include "BluetoothSerial.h"

BluetoothSerial SerialBT;

void setup()
{
    Serial.begin(115200);

    SerialBT.begin("ESP32_BT");

    Serial.println("Bluetooth Started");
}

void loop()
{
    if(SerialBT.available())
    {
        char data = SerialBT.read();

        Serial.print("Received: ");
        Serial.println(data);
    }
}
```

---

## Example 2: Smartphone Controlled LED

### Components

* ESP32
* LED
* 220 Ω resistor

### Working

```
Smartphone
      |
Bluetooth Command
      |
ESP32
      |
GPIO Control
      |
LED
```

Example commands:

```
ON  → LED ON

OFF → LED OFF
```

---

## Example 3: Bluetooth Data Transmission

The ESP32 can continuously send sensor data.

```cpp
void loop()
{
    SerialBT.println("Temperature: 25°C");

    delay(1000);
}
```

Applications:

* Wireless sensors
* Robot control
* Home automation

---

# Common Bluetooth Problems

| Problem                | Solution                    |
| ---------------------- | --------------------------- |
| Device not visible     | Enable Bluetooth discovery  |
| Pairing failure        | Remove old paired devices   |
| Data not received      | Verify serial communication |
| Frequent disconnection | Reduce distance             |

---

# Summary

Bluetooth Classic provides a simple method to control IoT devices using smartphones without requiring an internet connection.
