# DHT Sensor Reading

```python
import Adafruit_DHT
import time

sensor = Adafruit_DHT.DHT11
pin = 4

while True:
    humidity, temperature = Adafruit_DHT.read(sensor, pin)

    if humidity and temperature:
        print("Temperature:", temperature)
        print("Humidity:", humidity)

    time.sleep(2)
```