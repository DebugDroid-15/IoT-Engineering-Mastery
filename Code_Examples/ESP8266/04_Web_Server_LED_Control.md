# ESP8266 Web Server LED Control

```cpp
#include <ESP8266WiFi.h>
#include <ESP8266WebServer.h>

const char* ssid = "Your_WIFI_Name";
const char* password = "Your_WIFI_Password";

ESP8266WebServer server(80);

void handleRoot() {
  server.send(
    200,
    "text/html",
    "<h1>ESP8266 LED Control</h1><a href='/on'>ON</a><br><a href='/off'>OFF</a>"
  );
}

void setup() {
  Serial.begin(115200);
  
  WiFi.begin(ssid, password);

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
  }

  server.on("/", handleRoot);

  server.on("/on", []() {
    digitalWrite(LED_BUILTIN, LOW);
    server.send(200, "text/plain", "LED ON");
  });

  server.on("/off", []() {
    digitalWrite(LED_BUILTIN, HIGH);
    server.send(200, "text/plain", "LED OFF");
  });

  pinMode(LED_BUILTIN, OUTPUT);

  server.begin();
}

void loop() {
  server.handleClient();
}
```