# API Authentication

```python
import requests

url = "https://api.example.com/private"

headers = {
    "Authorization": "Bearer YOUR_TOKEN"
}

response = requests.get(
    url,
    headers=headers
)

print(response.status_code)
print(response.text)
```