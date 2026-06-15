# AJAX Data Updates

```javascript
setInterval(() => {
    fetch("/sensor")
    .then(response => response.text())
    .then(data => {
        document.getElementById("value")
        .innerHTML = data;
    });
}, 1000);
```