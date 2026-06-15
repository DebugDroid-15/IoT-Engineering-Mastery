# MQTT Smart Home System

```python
import paho.mqtt.client as mqtt

def on_message(client, userdata, msg):
    command = msg.payload.decode()

    if command == "LIGHT_ON":
        print("Light Turned ON")

    elif command == "LIGHT_OFF":
        print("Light Turned OFF")

client = mqtt.Client()

client.on_message = on_message

client.connect(
    "broker.hivemq.com",
    1883,
    60
)

client.subscribe(
    "smart_home/control"
)

client.loop_forever()
```