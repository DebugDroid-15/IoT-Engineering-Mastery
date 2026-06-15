# Sending Sensor Data to API

```python
import requests
import random
import time

url = "https://api.example.com/sensor"

while True:
    data = {
        "temperature": random.randint(20, 35),
        "humidity": random.randint(40, 70)
    }

    response = requests.post(
        url,
        json=data
    )

    print(response.status_code)

    time.sleep(5)
```