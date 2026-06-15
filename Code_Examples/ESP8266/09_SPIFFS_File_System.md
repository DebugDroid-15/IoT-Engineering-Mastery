# ESP8266 SPIFFS File System

```cpp
#include <FS.h>

void setup() {
  Serial.begin(115200);

  SPIFFS.begin();

  File file = SPIFFS.open("/data.txt", "w");

  file.println("Hello SPIFFS");
  file.close();

  file = SPIFFS.open("/data.txt", "r");

  while (file.available()) {
    Serial.write(file.read());
  }

  file.close();
}

void loop() {
}
```