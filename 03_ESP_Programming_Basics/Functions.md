# 🔧 Functions and Modular Programming in ESP32

## Introduction

As IoT projects become larger and more complex, writing all code inside the `loop()` function becomes difficult to maintain and debug.

Functions allow programmers to divide a large program into smaller, reusable blocks. Each function performs a specific task, making embedded applications more organized, readable, and easier to update.

In ESP32 and Arduino programming, functions are heavily used for:

* Reading sensors
* Controlling actuators
* Handling WiFi communication
* Sending cloud data
* Processing calculations
* Managing displays and user interfaces

---

# What is a Function?

A function is a block of code that performs a particular operation and can be called whenever required.

Example:

```cpp
void turnOnLED()
{
    digitalWrite(2, HIGH);
}
```

The function `turnOnLED()` can now be used anywhere in the program.

---

# Advantages of Using Functions

Functions provide several benefits:

* Code reusability
* Better organization
* Easier debugging
* Reduced repetition
* Improved readability
* Simplified teamwork in large projects

---

# Function Structure

A function has four main parts:

1. Return type
2. Function name
3. Parameters
4. Function body

General syntax:

```cpp
return_type functionName(parameters)
{
    // Code to execute
}
```

Example:

```cpp
int addNumbers(int a, int b)
{
    int sum = a + b;
    return sum;
}
```

---

# Function Declaration and Definition

Functions can be declared before they are used.

## Function Declaration (Prototype)

```cpp
float readTemperature();
```

The compiler learns that this function exists.

---

## Function Definition

```cpp
float readTemperature()
{
    float temp = 25.5;
    return temp;
}
```

---

# Calling a Function

A function executes only when it is called.

Example:

```cpp
void setup()
{
    Serial.begin(115200);
    turnOnLED();
}
```

Execution flow:

```
setup()
   |
   |
turnOnLED()
   |
   |
Return to setup()
```

---

# Functions with No Parameters and No Return Value

These are common for controlling hardware.

Example:

```cpp
void startMotor()
{
    digitalWrite(5, HIGH);
}
```

The keyword `void` means the function does not return anything.

---

# Functions with Parameters

Parameters allow information to be passed into a function.

Example:

```cpp
void setBrightness(int value)
{
    analogWrite(2, value);
}
```

Calling:

```cpp
setBrightness(150);
```

The value `150` is passed to the function.

---

# Functions with Return Values

A function can send information back to the caller.

Example:

```cpp
float calculateVoltage(int adcValue)
{
    return adcValue * 3.3 / 4095;
}
```

Usage:

```cpp
float voltage;

voltage = calculateVoltage(sensorValue);
```

---

# Local and Global Variables in Functions

## Local Variables

Created inside a function.

Example:

```cpp
void calculate()
{
    int result = 10;
}
```

The variable `result` exists only inside `calculate()`.

---

## Global Variables

Created outside all functions.

Example:

```cpp
int counter = 0;

void loop()
{
    counter++;
}
```

Global variables can be accessed by every function.

---

# Function Overloading in C++

C++ allows multiple functions with the same name but different parameters.

Example:

```cpp
void display(int number)
{
    Serial.println(number);
}

void display(String text)
{
    Serial.println(text);
}
```

The compiler chooses the correct function based on the input.

---

# Recursion

Recursion occurs when a function calls itself.

Example:

```cpp
int factorial(int n)
{
    if(n == 0)
    {
        return 1;
    }

    return n * factorial(n - 1);
}
```

Although recursion is powerful, it is used carefully in embedded systems because it consumes stack memory.

---

# Practical ESP32 Example: Reading a Sensor

Instead of writing everything in `loop()`, create separate functions.

```cpp
const int sensorPin = 34;


float readSensor()
{
    int adc = analogRead(sensorPin);

    float voltage = adc * 3.3 / 4095;

    return voltage;
}


void setup()
{
    Serial.begin(115200);
}


void loop()
{
    float value = readSensor();

    Serial.print("Voltage: ");
    Serial.println(value);

    delay(1000);
}
```

---

# Modular Programming

Large IoT systems are usually divided into modules.

Example:

```
Smart Home System

        Main Program
             |
--------------------------------
|              |               |
Sensor      WiFi Module    Display Module
Module
|
Temperature
Humidity
Motion
```

Each module contains its own functions.

---

# Real-World IoT Function Design

A weather station may use separate functions:

```cpp
void connectWiFi();

float readTemperature();

float readHumidity();

void uploadCloudData();

void checkAlarm();
```

This makes the system easier to develop and maintain.

---

# Passing Arrays to Functions

Arrays can also be sent to functions.

Example:

```cpp
void printValues(int data[], int size)
{
    for(int i = 0; i < size; i++)
    {
        Serial.println(data[i]);
    }
}
```

---

# Common Mistakes

## 1. Forgetting the Return Statement

Wrong:

```cpp
int getValue()
{
    int x = 5;
}
```

Correct:

```cpp
int getValue()
{
    return 5;
}
```

---

## 2. Creating Very Large Functions

Bad:

```
loop()
{
  500 lines of code
}
```

Good:

```
loop()
{
  readSensor();
  processData();
  sendData();
}
```

---

# Best Practices

* Give functions meaningful names.
* Keep one function responsible for one task.
* Avoid unnecessary global variables.
* Reuse functions whenever possible.
* Break large IoT applications into modules.
* Document important functions with comments.

---

# Summary

In this chapter, you learned:

* What functions are.
* Function declaration and definition.
* Parameters and return values.
* Local and global scope.
* Function overloading.
* Recursion.
* Modular programming.
* Real-world ESP32 function design.

Functions are one of the most important tools for writing clean, scalable, and professional embedded software.

---

# Next Topic

➡️ Libraries and Using External Code in ESP32 Projects
