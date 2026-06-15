# ESP32 Deep Sleep Mode

```cpp
#include "esp_sleep.h"

#define SLEEP_TIME 10

void setup() {
  Serial.begin(115200);

  Serial.println("Going to Sleep");

  esp_sleep_enable_timer_wakeup(
    SLEEP_TIME * 1000000
  );

  esp_deep_sleep_start();
}

void loop() {
}
```