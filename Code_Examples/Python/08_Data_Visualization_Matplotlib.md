# Matplotlib Data Visualization

```python
import matplotlib.pyplot as plt

time = [1, 2, 3, 4, 5]
temperature = [25, 26, 28, 27, 29]

plt.plot(time, temperature)

plt.xlabel("Time")
plt.ylabel("Temperature")
plt.title("Sensor Data")

plt.show()
```