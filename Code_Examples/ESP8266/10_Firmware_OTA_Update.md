# ESP8266 OTA Firmware Update

```cpp
#include <ESP8266WiFi.h>
#include <ArduinoOTA.h>

const char* ssid = "Your_WIFI_Name";
const char* password = "Your_WIFI_Password";

void setup() {
  Serial.begin(115200);

  WiFi.begin(ssid, password);

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
  }

  ArduinoOTA.begin();

  Serial.println("OTA Ready");
}

void loop() {
  ArduinoOTA.handle();
}
```