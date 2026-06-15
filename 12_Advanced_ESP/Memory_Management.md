# 🧠 Memory Management in ESP32

## Introduction

Memory management is an important part of embedded system design. Efficient memory usage improves system stability, performance, and reliability.

ESP32 contains different types of memory that serve specific purposes.

---

# ESP32 Memory Architecture

Main memory types:

- Flash Memory
- SRAM
- RTC Memory
- External PSRAM (available on some boards)

---

# 1. Flash Memory

Used to store:

- Program code.
- Libraries.
- Filesystems.
- Configuration data.

Characteristics:

- Non-volatile.
- Data remains after power loss.

---

# 2. SRAM

Used during program execution.

Stores:

- Variables.
- Stack.
- Heap.
- Task information.

Characteristics:

- Very fast.
- Data is lost when power is removed.

---

# 3. RTC Memory

RTC memory remains available during deep sleep.

Applications:

- Wake-up counters.
- Sensor history.
- Device state information.

Example:

```cpp
RTC_DATA_ATTR int bootCount = 0;
```

---

# Stack and Heap

## Stack

Stores:

- Function variables.
- Return addresses.
- Task data.

Each FreeRTOS task has its own stack.

---

## Heap

Used for dynamic memory allocation.

Example:

```cpp
int *data = (int*) malloc(100 * sizeof(int));
```

Memory should be released after use:

```cpp
free(data);
```

---

# Memory Problems

## Memory Leak

Occurs when allocated memory is not released.

Example:

```
malloc()
   |
No free()
   |
Memory Loss
```

---

## Stack Overflow

Occurs when a task uses more stack memory than assigned.

Symptoms:

- Random resets.
- System crashes.
- Unexpected behavior.

---

# Checking Free Heap

Example:

```cpp
Serial.println(ESP.getFreeHeap());
```

This displays available RAM.

---

# Memory Optimization Techniques

## Use Smaller Data Types

Example:

```
int  → 4 bytes
short → 2 bytes
byte → 1 byte
```

---

## Avoid Large Global Arrays

Large arrays consume RAM continuously.

---

## Store Constant Data in Flash

Use:

```cpp
const char message[] = "ESP32";
```

---

## Reduce String Usage

Prefer:

```
char arrays
```

instead of excessive dynamic String objects.

---

# File Systems

ESP32 can use flash file systems:

- SPIFFS
- LittleFS

Applications:

- HTML pages.
- Configuration files.
- Logs.

---

# Memory Management in IoT Projects

Example:

```
ESP32 Weather Station

Flash:
Program + Web Pages

RAM:
Sensor Data + WiFi Buffers

RTC:
Sleep Counter
```

---

# Best Practices

✔ Monitor free memory regularly.

✔ Avoid unnecessary dynamic allocation.

✔ Optimize task stack sizes.

✔ Release unused memory.

✔ Test the system for long periods.

---

# Summary

Proper memory management is essential for stable ESP32 applications. Understanding Flash, SRAM, RTC memory, stack, and heap allows engineers to design reliable IoT systems.