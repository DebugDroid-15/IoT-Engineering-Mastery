# MQTT Basic Connection

```python
import paho.mqtt.client as mqtt

broker = "broker.hivemq.com"
port = 1883

client = mqtt.Client()

client.connect(broker, port, 60)

print("Connected to MQTT Broker")

client.loop_forever()
```