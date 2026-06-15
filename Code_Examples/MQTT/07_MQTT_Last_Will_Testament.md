# MQTT Last Will and Testament

```python
import paho.mqtt.client as mqtt

client = mqtt.Client()

client.will_set(
    "device/status",
    "Device Offline",
    qos=1,
    retain=True
)

client.connect(
    "broker.hivemq.com",
    1883,
    60
)

client.publish(
    "device/status",
    "Device Online",
    retain=True
)

client.loop_forever()
```