# Python Serial Communication

```python
import serial
import time

ser = serial.Serial("COM3", 9600)
time.sleep(2)

while True:
    data = ser.readline().decode().strip()
    print("Received:", data)
```