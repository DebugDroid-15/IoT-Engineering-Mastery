# HTTPS TLS Communication

```python
import requests

url = "https://secure-api.example.com"

response = requests.get(
    url,
    verify=True
)

print("Secure Connection Successful")
print(response.text)
```