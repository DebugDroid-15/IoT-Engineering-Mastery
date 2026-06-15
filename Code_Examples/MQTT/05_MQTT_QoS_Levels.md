# MQTT QoS Levels

```python
import paho.mqtt.client as mqtt

client = mqtt.Client()

client.connect(
    "broker.hivemq.com",
    1883,
    60
)

client.publish(
    "sensor/data",
    "QoS 0 Message",
    qos=0
)

client.publish(
    "sensor/data",
    "QoS 1 Message",
    qos=1
)

client.publish(
    "sensor/data",
    "QoS 2 Message",
    qos=2
)

print("All messages sent")
```