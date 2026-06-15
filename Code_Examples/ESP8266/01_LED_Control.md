# ESP8266 LED Control

```cpp
const int ledPin = LED_BUILTIN;

void setup() {
  pinMode(ledPin, OUTPUT);
}

void loop() {
  digitalWrite(ledPin, LOW);
  delay(1000);

  digitalWrite(ledPin, HIGH);
  delay(1000);
}
```