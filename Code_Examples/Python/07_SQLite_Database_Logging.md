# SQLite Database Logging

```python
import sqlite3
import datetime

database = sqlite3.connect("sensor.db")

cursor = database.cursor()

cursor.execute(
    """
    CREATE TABLE IF NOT EXISTS sensor_data(
        time TEXT,
        value REAL
    )
    """
)

value = 25.6

cursor.execute(
    "INSERT INTO sensor_data VALUES (?, ?)",
    (str(datetime.datetime.now()), value)
)

database.commit()
database.close()
```