# ESP32 HTTP Client

```cpp
#include <WiFi.h>
#include <HTTPClient.h>

const char* ssid = "YOUR_WIFI";
const char* password = "YOUR_PASSWORD";

void setup() {
  Serial.begin(115200);

  WiFi.begin(ssid, password);

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
  }

  HTTPClient http;

  http.begin("http://example.com/data");

  int code = http.GET();

  Serial.println(code);

  String payload = http.getString();

  Serial.println(payload);

  http.end();
}

void loop() {
}
```