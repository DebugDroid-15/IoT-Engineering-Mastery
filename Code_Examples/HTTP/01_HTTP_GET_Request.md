# HTTP GET Request

```python
import requests

url = "https://api.example.com/data"

response = requests.get(url)

print("Status Code:", response.status_code)
print("Response Data:")
print(response.text)
```