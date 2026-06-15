# ESP32 MQTT Cloud Communication

```cpp
#include <WiFi.h>
#include <PubSubClient.h>

const char* ssid = "YOUR_WIFI";
const char* password = "YOUR_PASSWORD";

WiFiClient espClient;
PubSubClient client(espClient);

void setup() {
  Serial.begin(115200);

  WiFi.begin(ssid, password);

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
  }

  client.setServer(
    "broker.hivemq.com",
    1883
  );
}

void loop() {
  if (!client.connected()) {
    client.connect("ESP32_Client");
  }

  client.publish(
    "iot/esp32/temp",
    "27.5"
  );

  delay(5000);
}
```