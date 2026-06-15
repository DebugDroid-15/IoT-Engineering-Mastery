# 📶 WiFi Examples for ESP32

## Example 1: Connect ESP32 to WiFi

```cpp
#include <WiFi.h>

const char* ssid = "Your_WiFi";
const char* password = "Password";

void setup()
{
    Serial.begin(115200);

    WiFi.begin(ssid, password);

    while(WiFi.status() != WL_CONNECTED)
    {
        delay(500);
        Serial.print(".");
    }

    Serial.println("Connected!");
    Serial.println(WiFi.localIP());
}

void loop()
{
}
```

---

## Example 2: ESP32 WiFi Access Point

The ESP32 creates its own wireless network.

```cpp
#include <WiFi.h>

const char* ssid = "ESP32_AP";
const char* password = "12345678";

void setup()
{
    Serial.begin(115200);

    WiFi.softAP(ssid, password);

    Serial.println("Access Point Started");
    Serial.println(WiFi.softAPIP());
}

void loop()
{
}
```

---

## Example 3: Automatic WiFi Reconnection

```cpp
#include <WiFi.h>

void reconnectWiFi()
{
    if(WiFi.status() != WL_CONNECTED)
    {
        WiFi.reconnect();
    }
}

void loop()
{
    reconnectWiFi();
    delay(1000);
}
```

---

## Example 4: Simple IoT Data Upload Flow

```
Temperature Sensor
        |
        ↓
      ESP32
        |
        ↓
       WiFi
        |
        ↓
 Cloud Platform
        |
        ↓
 Mobile Dashboard
```

---

# Common WiFi Debugging

| Problem              | Solution                |
| -------------------- | ----------------------- |
| No connection        | Check SSID and password |
| Frequent disconnects | Implement reconnection  |
| Weak signal          | Move closer to router   |
| Restarting ESP32     | Check power supply      |

---

# Summary

WiFi allows ESP32 devices to communicate with cloud servers, mobile applications, and other network devices.
