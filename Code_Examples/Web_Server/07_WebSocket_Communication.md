# WebSocket Communication

```javascript
let socket = new WebSocket(
    "ws://192.168.1.10:81"
);

socket.onopen = function() {
    console.log("Connected");
};

socket.onmessage = function(event) {
    console.log(
        "Data:",
        event.data
    );
};

socket.send("LED_ON");
```