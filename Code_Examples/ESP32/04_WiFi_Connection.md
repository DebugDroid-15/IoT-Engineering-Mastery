# ESP32 WiFi Connection

```cpp
#include <WiFi.h>

const char* ssid = "Your_WIFI_Name";
const char* password = "Your_WIFI_Password";

void setup() {
  Serial.begin(115200);

  WiFi.begin(ssid, password);

  while (WiFi.status() != WL_CONNECTED) {
    delay(1000);
    Serial.println("Connecting...");
  }

  Serial.println("WiFi Connected");
  Serial.println(WiFi.localIP());
}

void loop() {
}
```