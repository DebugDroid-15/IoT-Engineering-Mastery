# ESP32 FreeRTOS Multitasking

```cpp
void TaskOne(void *parameter) {
  while (true) {
    Serial.println("Task One Running");
    vTaskDelay(1000 / portTICK_PERIOD_MS);
  }
}

void TaskTwo(void *parameter) {
  while (true) {
    Serial.println("Task Two Running");
    vTaskDelay(500 / portTICK_PERIOD_MS);
  }
}

void setup() {
  Serial.begin(115200);

  xTaskCreate(
    TaskOne,
    "Task1",
    1000,
    NULL,
    1,
    NULL
  );

  xTaskCreate(
    TaskTwo,
    "Task2",
    1000,
    NULL,
    1,
    NULL
  );
}

void loop() {
}
```