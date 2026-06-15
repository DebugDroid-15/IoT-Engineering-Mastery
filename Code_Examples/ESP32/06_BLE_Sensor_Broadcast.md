# ESP32 BLE Sensor Broadcast

```cpp
#include <BLEDevice.h>
#include <BLEServer.h>
#include <BLEUtils.h>

BLECharacteristic *characteristic;

void setup() {
  BLEDevice::init("ESP32_BLE");

  BLEServer *server = BLEDevice::createServer();

  BLEService *service =
    server->createService("1234");

  characteristic =
    service->createCharacteristic(
      "5678",
      BLECharacteristic::PROPERTY_READ |
      BLECharacteristic::PROPERTY_NOTIFY
    );

  characteristic->setValue("25.5 C");

  service->start();

  BLEAdvertising *advertising =
    BLEDevice::getAdvertising();

  advertising->start();
}

void loop() {
}
```