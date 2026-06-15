# 💻 C/C++ Basics for ESP32 and Arduino Programming

## Introduction

The majority of Arduino, ESP32, and ESP8266 programs are written using the **C/C++ programming language**. Understanding the fundamentals of C/C++ is essential for developing efficient embedded and IoT applications.

C/C++ gives programmers direct control over hardware resources such as memory, GPIO pins, sensors, communication peripherals, and timing functions.

---

# Why C/C++ for Embedded Systems?

Embedded systems require programs that are:

* Fast and efficient.
* Memory optimized.
* Able to communicate directly with hardware.
* Reliable for continuous operation.

C/C++ provides low-level control while also supporting high-level programming concepts.

---

# Structure of a C/C++ Program

A simple C/C++ program contains:

1. Header files
2. Global variables
3. Main functions
4. Statements and expressions

Example:

```cpp
#include <iostream>

int main()
{
    int number = 10;

    std::cout << "Value = " << number;

    return 0;
}
```

---

# Data Types

Data types define what kind of information a variable can store.

## Integer Data Types

| Data Type | Description      | Example |
| --------- | ---------------- | ------- |
| int       | Whole numbers    | 100     |
| short     | Smaller integers | 10      |
| long      | Large integers   | 100000  |
| char      | Single character | 'A'     |

---

## Decimal Data Types

| Type   | Usage                    |
| ------ | ------------------------ |
| float  | Single precision decimal |
| double | Double precision decimal |

Example:

```cpp
float temperature = 27.5;
double voltage = 3.3005;
```

---

## Boolean Data Type

A boolean can store only two values.

* `true`
* `false`

Example:

```cpp
bool ledStatus = true;
```

---

# Variables

A variable is a named memory location used to store data.

Syntax:

```cpp
data_type variable_name = value;
```

Examples:

```cpp
int speed = 100;
float humidity = 65.5;
char grade = 'A';
```

---

# Constants

Constants store values that should not change during program execution.

Using `const`:

```cpp
const int LED_PIN = 2;
```

Benefits:

* Prevents accidental modification.
* Makes code easier to understand.

---

# Operators in C/C++

## Arithmetic Operators

| Operator | Function       |
| -------- | -------------- |
| +        | Addition       |
| -        | Subtraction    |
| *        | Multiplication |
| /        | Division       |
| %        | Modulus        |

Example:

```cpp
int sum = 10 + 5;
```

---

## Comparison Operators

Used to compare values.

| Operator | Meaning          |
| -------- | ---------------- |
| ==       | Equal to         |
| !=       | Not equal        |
| >        | Greater than     |
| <        | Less than        |
| >=       | Greater or equal |
| <=       | Less or equal    |

Example:

```cpp
if(temperature > 40)
{
    // Take action
}
```

---

# Decision Making

## if Statement

Executes code only when a condition is true.

Example:

```cpp
if(lightLevel < 100)
{
    turnLightOn();
}
```

---

## if-else Statement

Example:

```cpp
if(doorOpen)
{
    alarmOn();
}
else
{
    alarmOff();
}
```

---

## switch Statement

Useful when multiple conditions exist.

Example:

```cpp
switch(mode)
{
    case 1:
        startMotor();
        break;

    case 2:
        stopMotor();
        break;
}
```

---

# Loops

Loops execute a block of code repeatedly.

---

## for Loop

Used when the number of repetitions is known.

Example:

```cpp
for(int i = 0; i < 10; i++)
{
    Serial.println(i);
}
```

---

## while Loop

Runs while a condition remains true.

Example:

```cpp
while(sensorValue < 500)
{
    readSensor();
}
```

---

# Arrays

Arrays store multiple values of the same type.

Example:

```cpp
int readings[5] = {10, 20, 30, 40, 50};
```

Accessing an element:

```cpp
int value = readings[0];
```

---

# Pointers (Important for Advanced Embedded Programming)

A pointer stores the address of another variable.

Example:

```cpp
int temperature = 25;
int *ptr = &temperature;
```

Pointers are useful for:

* Memory management.
* Working with hardware registers.
* Efficient data transfer.

---

# C++ Object-Oriented Features

C++ supports:

* Classes.
* Objects.
* Encapsulation.
* Inheritance.
* Polymorphism.

Example:

```cpp
class LED
{
public:
    void turnOn()
    {
        digitalWrite(2, HIGH);
    }
};
```

---

# Common Programming Mistakes

## Missing Semicolon

Incorrect:

```cpp
int value = 10
```

Correct:

```cpp
int value = 10;
```

---

## Assignment vs Comparison

Wrong:

```cpp
if(value = 5)
```

Correct:

```cpp
if(value == 5)
```

---

# Best Practices for Embedded Programming

* Use meaningful variable names.
* Avoid unnecessary global variables.
* Comment complex sections of code.
* Keep functions small and focused.
* Use constants for pin numbers.
* Check sensor values before using them.

---

# Example: LED Blink Logic

The following logic is used in almost every embedded system.

```cpp
const int LED = 2;

void setup()
{
    pinMode(LED, OUTPUT);
}

void loop()
{
    digitalWrite(LED, HIGH);
    delay(1000);

    digitalWrite(LED, LOW);
    delay(1000);
}
```

This program repeatedly turns an LED ON and OFF every one second.

---

# Summary

In this chapter you learned:

* The importance of C/C++ in IoT development.
* Data types and variables.
* Operators and expressions.
* Decision-making statements.
* Loops and arrays.
* Pointers.
* Basic object-oriented concepts.
* Embedded programming best practices.

Mastering C/C++ fundamentals is the first step toward becoming a professional ESP32, Arduino, and embedded systems developer.

---

## Next Topic

➡️ Arduino Program Structure (`setup()` and `loop()`)
