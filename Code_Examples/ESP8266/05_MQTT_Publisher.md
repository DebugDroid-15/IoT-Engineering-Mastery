# ESP8266 MQTT Publisher

```cpp
#include <ESP8266WiFi.h>
#include <PubSubClient.h>

WiFiClient client;
PubSubClient mqtt(client);

void setup() {
  Serial.begin(115200);
}

void loop() {
  mqtt.publish("esp8266/data", "Hello from ESP8266");
  delay(5000);
}
```