# JavaScript Device Control

```javascript
function ledOn() {
    console.log("LED ON Command Sent");
}

function ledOff() {
    console.log("LED OFF Command Sent");
}

document.getElementById("onButton")
        .addEventListener("click", ledOn);

document.getElementById("offButton")
        .addEventListener("click", ledOff);
```