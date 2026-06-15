# ESP32 Analog Sensor Reading

```cpp
const int sensorPin = 34;

void setup() {
  Serial.begin(115200);
}

void loop() {
  int value = analogRead(sensorPin);

  Serial.print("Sensor Value: ");
  Serial.println(value);

  delay(500);
}
```