# ESP8266 MQTT Subscriber

```cpp
#include <ESP8266WiFi.h>
#include <PubSubClient.h>

WiFiClient client;
PubSubClient mqtt(client);

void callback(char* topic, byte* payload, unsigned int length) {
  Serial.print("Message Received: ");

  for (int i = 0; i < length; i++) {
    Serial.print((char)payload[i]);
  }

  Serial.println();
}

void setup() {
  Serial.begin(115200);

  mqtt.setCallback(callback);
}

void loop() {
  mqtt.loop();
}
```