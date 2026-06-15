# 📦 Variables and Data Handling in ESP32 Programming

## Introduction

Variables are one of the most fundamental concepts in programming. In ESP32 and Arduino development, variables are used to store sensor readings, device states, configuration values, communication data, and calculations.

A variable is a named location in memory where a value can be stored and modified during program execution.

---

# Variable Declaration

The basic syntax is:

```cpp
data_type variable_name = value;
```

Example:

```cpp
int temperature = 25;
float humidity = 67.5;
bool ledState = true;
char grade = 'A';
```

---

# Common Data Types in ESP Programming

| Data Type | Size            | Range           | Example Use      |
| --------- | --------------- | --------------- | ---------------- |
| bool      | 1 byte          | true/false      | LED status       |
| char      | 1 byte          | -128 to 127     | Single character |
| int       | 4 bytes         | ±2 billion      | Sensor values    |
| float     | 4 bytes         | Decimal numbers | Temperature      |
| double    | 8 bytes (ESP32) | High precision  | Calculations     |
| String    | Variable        | Text            | WiFi name        |

---

# Integer Variables

Used to store whole numbers.

Example:

```cpp
int distance = 150;
int lightValue = 900;
```

Applications:

* ADC sensor readings
* Counters
* Timing values

---

# Floating Point Variables

Used for decimal values.

Example:

```cpp
float temperature = 27.56;
float voltage = 3.3;
```

Applications:

* Temperature
* Humidity
* Voltage measurements

---

# Boolean Variables

Store only two states:

* `true`
* `false`

Example:

```cpp
bool motorStatus = false;
```

Used in:

* Switch states
* Alarm systems
* Device status tracking

---

# Character Variables

Store a single ASCII character.

Example:

```cpp
char command = 'A';
```

Used in:

* Serial commands
* Protocol messages

---

# String Variables

Store text data.

Example:

```cpp
String wifiName = "Home_Network";
```

Applications:

* WiFi credentials
* MQTT topics
* Messages

---

# Variable Scope

## 1. Global Variables

Declared outside functions.

Example:

```cpp
int sensorValue = 0;

void setup()
{
}

void loop()
{
    sensorValue = analogRead(34);
}
```

Advantages:

* Accessible by all functions
* Maintains value throughout program execution

---

## 2. Local Variables

Declared inside a function.

Example:

```cpp
void loop()
{
    int temperature = 30;
}
```

Advantages:

* Saves memory
* Prevents accidental modification

---

# Constants

Constants store values that should never change.

Using `const`:

```cpp
const int LED_PIN = 2;
```

Advantages:

* Prevents accidental changes
* Makes code easier to understand

---

# Arrays

Arrays store multiple values of the same type.

Example:

```cpp
int temperatureReadings[5] =
{
    25,
    26,
    27,
    28,
    29
};
```

Accessing values:

```cpp
int value = temperatureReadings[0];
```

---

# Multidimensional Arrays

Used for storing tables of information.

Example:

```cpp
int matrix[2][3] =
{
    {1,2,3},
    {4,5,6}
};
```

Applications:

* Display graphics
* Sensor grids
* Lookup tables

---

# Type Conversion

## Automatic Conversion

```cpp
int value = 10;
float result = value;
```

The integer automatically becomes a float.

---

## Manual Conversion

Example:

```cpp
float voltage = 3.7;
int roundedValue = (int) voltage;
```

Output:

```
roundedValue = 3
```

---

# Memory Considerations for ESP32

Efficient memory usage is important in embedded systems.

## Avoid Large Global Variables

Bad:

```cpp
int data[10000];
```

Large arrays consume RAM.

---

## Use Appropriate Data Types

Good:

```cpp
bool ledState;
```

instead of:

```cpp
int ledState;
```

---

# Volatile Variables

Used when a variable can change unexpectedly, such as during an interrupt.

Example:

```cpp
volatile int buttonCount = 0;
```

---

# Example: Temperature Monitoring Program

```cpp
const int sensorPin = 34;

float temperature = 0;
bool warning = false;

void setup()
{
    Serial.begin(115200);
}

void loop()
{
    int reading = analogRead(sensorPin);

    temperature = reading * 0.1;

    if(temperature > 40)
    {
        warning = true;
    }
    else
    {
        warning = false;
    }

    Serial.println(temperature);

    delay(1000);
}
```

---

# Common Mistakes

## 1. Using an Uninitialized Variable

Wrong:

```cpp
int value;

Serial.println(value);
```

The value may contain random data.

---

Correct:

```cpp
int value = 0;
```

---

## 2. Choosing the Wrong Data Type

Wrong:

```cpp
int temperature = 25.7;
```

Decimal part is lost.

Correct:

```cpp
float temperature = 25.7;
```

---

# Best Practices

* Use meaningful names.
* Initialize variables.
* Use `const` for fixed values.
* Minimize global variables.
* Choose the smallest suitable data type.
* Avoid unnecessary dynamic memory allocation.

---

# Summary

You have learned:

* Variable declaration and initialization
* ESP32 data types
* Global and local scope
* Constants
* Arrays
* Type conversion
* Memory optimization techniques

Proper management of variables is essential for creating efficient and reliable IoT applications.

---

## Next Topic

➡️ Functions and Modular Programming in ESP32
