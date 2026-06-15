# IoT Control Panel Project

```html
<!DOCTYPE html>
<html>

<head>
<style>
button {
    padding: 15px;
    margin: 5px;
}
</style>
</head>

<body>

<h1>Smart Home Control</h1>

<button onclick="control('light')">
    Light
</button>

<button onclick="control('fan')">
    Fan
</button>

<script>
function control(device) {
    fetch("/control?device=" + device);
}
</script>

</body>

</html>
```