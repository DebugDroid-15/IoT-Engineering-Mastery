# 🗄️ Database Design for IoT Systems

## Introduction

A database is the storage center of an IoT system. It stores sensor readings, device information, user data, configuration settings, and historical records.

A well-designed database allows IoT applications to handle millions of data points efficiently while maintaining fast access and reliability.

---

# Role of Databases in IoT

Databases are responsible for:

- Storing sensor data.
- Managing device information.
- Recording events and alarms.
- Maintaining user accounts.
- Storing configurations.
- Supporting data analytics.

---

# IoT Database Architecture

```
Sensors
   |
ESP32 / Raspberry Pi
   |
MQTT / HTTP
   |
Cloud Server
   |
Database
   |
Dashboard / Mobile App
```

---

# Types of Databases

## 1. SQL Databases

SQL databases store data in structured tables.

Examples:

- MySQL
- PostgreSQL
- SQLite

Example table:

```
Sensor_Data

--------------------------------
ID | Temperature | Humidity | Time
--------------------------------
1  |     25      |    60    | 10:00
2  |     26      |    58    | 10:05
```

### Advantages

- Strong data consistency.
- Complex queries.
- Relationships between tables.

### Limitations

- Less flexible for changing data structures.
- Scaling can be complex.

---

## 2. NoSQL Databases

NoSQL databases store data in flexible formats.

Examples:

- MongoDB
- Firebase Realtime Database
- Cassandra

Example JSON document:

```json
{
 "Device_ID": "ESP32_001",
 "Temperature": 26,
 "Humidity": 65,
 "Timestamp": "2025-01-01 10:00"
}
```

### Advantages

- Flexible structure.
- Easy horizontal scaling.
- Suitable for large IoT networks.

### Limitations

- Complex relationships are difficult.
- Some systems may provide weaker consistency.

---

# Time-Series Databases

IoT devices generate data based on time.

Specialized databases:

- InfluxDB.
- TimescaleDB.
- OpenTSDB.

Example:

```
Temperature:
10:00 → 25°C
10:05 → 26°C
10:10 → 27°C
```

Applications:

- Industrial monitoring.
- Energy systems.
- Environmental tracking.

---

# Database Schema Design

A professional IoT database commonly contains:

## Device Table

Stores:

- Device ID.
- Device type.
- Firmware version.
- Location.
- Status.

---

## Sensor Data Table

Stores:

- Timestamp.
- Sensor values.
- Device ID.

---

## User Table

Stores:

- User information.
- Permissions.
- Authentication details.

---

# Data Storage Strategy

## Continuous Logging

```
Every 10 Seconds:
Read Sensor
     |
Store Data
```

Useful for:

- Weather stations.
- Industrial machines.

---

## Event-Based Logging

Data is stored only when an event occurs.

Examples:

- Motion detected.
- Temperature threshold exceeded.
- Device failure.

---

# Data Retention

Old data can be:

- Archived.
- Compressed.
- Deleted after a period.

This reduces storage costs.

---

# Database Security

Important techniques:

- Data encryption.
- Access control.
- User authentication.
- Database backups.
- Activity monitoring.

---

# Database Optimization

Methods include:

- Indexing.
- Data compression.
- Partitioning.
- Caching.

---

# Real-World Example

## Smart Factory Database

Stores:

```
Machine ID
Temperature
Vibration
Voltage
Current
Timestamp
```

The data is later analyzed to predict machine failures.

---

# Best Practices

✔ Store timestamps with all records.

✔ Separate device and user data.

✔ Use appropriate database types.

✔ Backup critical information.

✔ Monitor database performance.

---

# Summary

Databases are the backbone of IoT analytics. Proper database selection and design ensure scalable, reliable, and efficient IoT systems.