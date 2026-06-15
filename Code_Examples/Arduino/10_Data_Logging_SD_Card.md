# SD Card Data Logging

```cpp
#include <SPI.h>
#include <SD.h>

const int chipSelect = 10;

void setup() {
  Serial.begin(9600);

  if (!SD.begin(chipSelect)) {
    Serial.println("SD Card Failed");
    return;
  }

  File dataFile = SD.open("data.txt", FILE_WRITE);

  if (dataFile) {
    dataFile.println("Sensor Data Logged");
    dataFile.close();

    Serial.println("Data Saved");
  } else {
    Serial.println("Error Opening File");
  }
}

void loop() {
}
```