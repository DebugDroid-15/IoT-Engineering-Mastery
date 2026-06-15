# ESP8266 Deep Sleep Mode

```cpp
void setup() {
  Serial.begin(115200);

  Serial.println("Going to Deep Sleep");

  ESP.deepSleep(10e6);
}

void loop() {
}
```