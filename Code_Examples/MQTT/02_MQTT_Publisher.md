# MQTT Publisher

```python
import paho.mqtt.client as mqtt
import time

client = mqtt.Client()

client.connect("broker.hivemq.com", 1883, 60)

while True:
    client.publish(
        "home/temperature",
        "25.6 C"
    )
    
    print("Message Published")
    
    time.sleep(5)
```