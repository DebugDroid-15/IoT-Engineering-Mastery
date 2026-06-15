# MQTT Subscriber

```python
import paho.mqtt.client as mqtt

def on_message(client, userdata, msg):
    print("Topic:", msg.topic)
    print("Message:", msg.payload.decode())

client = mqtt.Client()

client.on_message = on_message

client.connect("broker.hivemq.com", 1883, 60)

client.subscribe("home/temperature")

client.loop_forever()
```