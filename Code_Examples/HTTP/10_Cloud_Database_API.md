# Cloud Database API Communication

```python
import requests

database_url = "https://database.example.com/data"

sensor_data = {
    "temperature": 26.8,
    "pressure": 1012
}

response = requests.post(
    database_url,
    json=sensor_data
)

if response.status_code == 200:
    print("Data Uploaded Successfully")
else:
    print("Upload Failed")
```