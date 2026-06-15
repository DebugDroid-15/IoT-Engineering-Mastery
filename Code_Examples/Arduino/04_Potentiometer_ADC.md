# Potentiometer ADC Reading

```cpp
const int potPin = A0;

void setup() {
  Serial.begin(9600);
}

void loop() {
  int value = analogRead(potPin);

  Serial.print("ADC Value: ");
  Serial.println(value);

  delay(500);
}
```