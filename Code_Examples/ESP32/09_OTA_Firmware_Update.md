# ESP32 OTA Firmware Update

```cpp
#include <WiFi.h>
#include <ArduinoOTA.h>

const char* ssid = "Your_WIFI_Name";
const char* password = "Your_WIFI_Password";

void setup() {
  Serial.begin(115200);

  WiFi.begin(ssid, password);

  while (WiFi.status() != WL_CONNECTED) {
    delay(1000);
  }

  ArduinoOTA.begin();

  Serial.println("OTA Ready");
}

void loop() {
  ArduinoOTA.handle();
}
```