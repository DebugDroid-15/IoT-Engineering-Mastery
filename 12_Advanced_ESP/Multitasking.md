# 🔄 Multitasking in ESP32

## Introduction

Multitasking is the ability of a microcontroller to execute multiple operations efficiently by dividing the processor time among different tasks.

ESP32 supports multitasking using the built-in FreeRTOS operating system and its dual-core processor architecture.

This enables complex IoT applications where sensor reading, wireless communication, user interfaces, and control systems operate simultaneously.

---

# Why Multitasking is Important

Without multitasking, a single task can block the entire program.

Example of a simple sequential system:

```
Read Sensor
     |
Send WiFi Data
     |
Update Display
     |
Control Actuator
     |
Repeat
```

If WiFi communication takes too much time, sensor readings and control operations may be delayed.

---

# Multitasking Architecture

Using FreeRTOS, tasks can operate independently.

```
                    ESP32 CPU
                        |
                  FreeRTOS Scheduler
                        |
------------------------------------------------
|                     |                        |
Sensor Task        Communication Task      Display Task
     |                     |                      |
Read Sensors        WiFi/MQTT Data          Update OLED
```

---

# Creating Multiple Tasks

Example system:

- Task 1 → Blink LED.
- Task 2 → Read sensor.
- Task 3 → Send data to cloud.

---

## Task 1: LED Control

```cpp
void LED_Task(void *parameter)
{
    while(true)
    {
        digitalWrite(2, HIGH);
        vTaskDelay(500 / portTICK_PERIOD_MS);

        digitalWrite(2, LOW);
        vTaskDelay(500 / portTICK_PERIOD_MS);
    }
}
```

---

## Task 2: Sensor Reading

```cpp
void Sensor_Task(void *parameter)
{
    while(true)
    {
        Serial.println("Reading Sensor");
        vTaskDelay(2000 / portTICK_PERIOD_MS);
    }
}
```

---

## Creating Tasks in Setup

```cpp
void setup()
{
    Serial.begin(115200);
    pinMode(2, OUTPUT);

    xTaskCreate(
        LED_Task,
        "LED Task",
        1000,
        NULL,
        1,
        NULL
    );

    xTaskCreate(
        Sensor_Task,
        "Sensor Task",
        1000,
        NULL,
        1,
        NULL
    );
}

void loop()
{
}
```

---

# Task Scheduling

FreeRTOS uses a scheduler to decide which task runs at a particular time.

Scheduling depends on:

- Task priority.
- Task state.
- Available CPU time.

---

# Task States

A task can exist in different states:

| State | Meaning |
|-------|---------|
| Running | Task currently using CPU |
| Ready | Waiting for CPU time |
| Blocked | Waiting for an event or delay |
| Suspended | Temporarily stopped |

---

# Dual-Core Multitasking

ESP32 contains:

- Core 0
- Core 1

Tasks can be assigned to a specific core.

Example:

```
Core 0
 |
WiFi Communication

Core 1
 |
Sensor Processing
```

---

# Creating Tasks on Specific Cores

Example:

```cpp
xTaskCreatePinnedToCore(
    Sensor_Task,
    "Sensor Task",
    10000,
    NULL,
    1,
    NULL,
    1
);
```

---

# Synchronization Problems

Multiple tasks may try to access the same resource.

Example:

```
Task A
 |
Serial Port
 |
Task B
```

This may cause data corruption.

Solutions:

- Mutexes.
- Semaphores.
- Queues.

---

# Practical IoT Example

Smart Home ESP32:

```
Task 1:
Read temperature sensor every second.

Task 2:
Handle WiFi and MQTT communication.

Task 3:
Update OLED display.

Task 4:
Control relays.
```

---

# Best Practices

✔ Keep tasks small and focused.

✔ Use appropriate priorities.

✔ Avoid long blocking delays.

✔ Use inter-task communication methods.

✔ Monitor CPU and memory usage.

---

# Common Problems

## System Freezes

Possible causes:

- Infinite loops without delays.
- Stack overflow.
- Resource conflicts.

---

## Unstable Performance

Solutions:

- Optimize task timing.
- Increase stack size.
- Reduce unnecessary processing.

---

# Summary

Multitasking allows ESP32 to handle several operations simultaneously. Combined with FreeRTOS and dual-core processing, it enables the development of advanced professional IoT systems.