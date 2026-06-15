# JSON Data Handling

```python
import json

sensor_data = {
    "temperature": 27,
    "humidity": 65,
    "device": "ESP32"
}

json_string = json.dumps(sensor_data)

print(json_string)

data = json.loads(json_string)

print(data["temperature"])
```