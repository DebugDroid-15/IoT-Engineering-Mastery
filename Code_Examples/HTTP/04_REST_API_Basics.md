# REST API Basics

```python
import requests

base_url = "https://api.example.com/users"

response = requests.get(base_url)

if response.status_code == 200:
    users = response.json()

    for user in users:
        print(user)
```