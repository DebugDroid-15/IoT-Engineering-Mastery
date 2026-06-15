# ESP32 Bluetooth Classic Communication

```cpp
#include "BluetoothSerial.h"

BluetoothSerial SerialBT;

void setup() {
  Serial.begin(115200);

  SerialBT.begin("ESP32_BT_Device");
  Serial.println("Bluetooth Started");
}

void loop() {
  if (SerialBT.available()) {
    char data = SerialBT.read();
    Serial.write(data);
  }

  if (Serial.available()) {
    char data = Serial.read();
    SerialBT.write(data);
  }
}
```