# Python Threading Multiple Sensors

```python
import threading
import time

def sensor_one():
    while True:
        print("Reading Sensor 1")
        time.sleep(1)

def sensor_two():
    while True:
        print("Reading Sensor 2")
        time.sleep(2)

thread1 = threading.Thread(target=sensor_one)
thread2 = threading.Thread(target=sensor_two)

thread1.start()
thread2.start()
```