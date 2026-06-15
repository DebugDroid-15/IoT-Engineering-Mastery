# Real-Time Sensor Dashboard

```html
<!DOCTYPE html>
<html>
<body>

<h1>Sensor Dashboard</h1>

<p>Temperature:
    <span id="temp">25</span> °C
</p>

<script>
setInterval(() => {
    document.getElementById("temp")
    .innerHTML = Math.random() * 30;
}, 1000);
</script>

</body>
</html>
```