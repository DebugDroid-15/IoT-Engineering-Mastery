# MQTT TLS Secure Connection

```python
import paho.mqtt.client as mqtt
import ssl

client = mqtt.Client()

client.tls_set(
    cert_reqs=ssl.CERT_REQUIRED
)

client.connect(
    "test.mosquitto.org",
    8883,
    60
)

print("Secure MQTT Connected")

client.loop_forever()
```