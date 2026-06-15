# HTTP POST Request

```python
import requests

url = "https://api.example.com/upload"

data = {
    "temperature": 25.6,
    "humidity": 60
}

response = requests.post(url, json=data)

print("Status Code:", response.status_code)
print(response.json())
```