# ⚙️ FreeRTOS in ESP32

## Introduction

FreeRTOS (Free Real-Time Operating System) is a lightweight operating system built into the ESP32 that allows multiple tasks to run efficiently.

Unlike traditional Arduino programs where everything runs inside the loop() function, FreeRTOS allows the ESP32 to perform multiple operations simultaneously.

---

# Why FreeRTOS?

FreeRTOS provides:

- Multitasking.
- Task scheduling.
- Priority management.
- Inter-task communication.
- Better CPU utilization.

---

# Real-Time System Concept

A real-time system responds to events within a defined time limit.

Examples:

- Industrial automation.
- Robotics.
- Medical devices.
- Autonomous vehicles.

---

# FreeRTOS Architecture

```
                 ESP32 CPU
                     |
              FreeRTOS Scheduler
                     |
     --------------------------------
     |              |               |
  Task 1         Task 2          Task 3
 Sensor        WiFi            Display
 Reading     Communication     Update
```

---

# What is a Task?

A task is an independent piece of code executed by the CPU.

Examples:

Task 1:
```
Read temperature sensor every second.
```

Task 2:
```
Send data to cloud every minute.
```

Task 3:
```
Update OLED display continuously.
```

---

# Creating a Task

Basic syntax:

```cpp
xTaskCreate(
    TaskFunction,
    "Task Name",
    StackSize,
    Parameters,
    Priority,
    TaskHandle
);
```

---

# ESP32 FreeRTOS Example

```cpp
void LED_Task(void *parameter)
{
    while(true)
    {
        Serial.println("LED Task Running");
        vTaskDelay(1000 / portTICK_PERIOD_MS);
    }
}

void setup()
{
    Serial.begin(115200);

    xTaskCreate(
        LED_Task,
        "LED Task",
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

# Task Priorities

Higher-priority tasks receive CPU time before lower-priority tasks.

Example:

| Priority | Task |
|---|---|
| 3 | Emergency system |
| 2 | Sensor reading |
| 1 | Display update |

---

# Dual-Core Processing

ESP32 has two CPU cores:

## Core 0

Typically handles:

- WiFi.
- Bluetooth.
- System tasks.

## Core 1

Usually runs:

- User applications.

---

# Pinning Tasks to a Core

Example:

```cpp
xTaskCreatePinnedToCore(
    TaskFunction,
    "Task",
    10000,
    NULL,
    1,
    NULL,
    1
);
```

---

# Inter-Task Communication

FreeRTOS provides:

- Queues.
- Semaphores.
- Mutexes.
- Event groups.

These allow tasks to exchange information safely.

---

# Common Problems

## Task Crash

Possible causes:

- Small stack size.
- Infinite memory allocation.
- Illegal pointer access.

---

## Slow System Performance

Solutions:

- Optimize task delays.
- Adjust priorities.
- Avoid blocking code.

---

# Real-World IoT Example

A smart factory node may run:

```
Core 0:
WiFi + MQTT Communication

Core 1:
Sensor Reading
Display Updates
Control Logic
```

---

# Advantages of FreeRTOS

- Professional system design.
- Efficient multitasking.
- Better resource management.
- Real-time response.

---

# Summary

FreeRTOS makes ESP32 capable of running complex IoT applications by dividing work into independent tasks managed by a real-time scheduler.