# MQTT Multiple Topics

```python
import paho.mqtt.client as mqtt

def callback(client, userdata, message):
    print(
        message.topic,
        message.payload.decode()
    )

client = mqtt.Client()

client.on_message = callback

client.connect(
    "broker.hivemq.com",
    1883,
    60
)

topics = [
    ("home/light", 0),
    ("home/fan", 0),
    ("home/temperature", 0)
]

client.subscribe(topics)

client.loop_forever()
```