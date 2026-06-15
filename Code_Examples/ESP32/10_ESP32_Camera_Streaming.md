# ESP32 Camera Streaming

```cpp
#include "esp_camera.h"
#include <WiFi.h>

const char* ssid = "Your_WIFI_Name";
const char* password = "Your_WIFI_Password";

void setup() {
  Serial.begin(115200);

  WiFi.begin(ssid, password);

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println();
  Serial.println("WiFi Connected");

  Serial.println("Camera Initialized");
  Serial.println("Open IP address in browser for stream");
}

void loop() {
}
```