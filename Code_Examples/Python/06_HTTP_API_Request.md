# HTTP API Request

```python
import requests

url = "https://api.github.com"

response = requests.get(url)

if response.status_code == 200:
    print(response.json())
else:
    print("Request Failed")
```