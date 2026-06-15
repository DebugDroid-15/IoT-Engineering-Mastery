# 🎨 HTML & CSS Basics for ESP32 Web Pages

## Introduction

ESP32 web servers display pages written using HTML and CSS. HTML creates the structure of the webpage, while CSS provides styling and visual design.

Understanding basic web development helps engineers create professional IoT dashboards.

---

# HTML (HyperText Markup Language)

HTML defines the content of a webpage.

Example:

```html
<h1>ESP32 Dashboard</h1>
<p>Temperature: 25°C</p>
<button>Turn LED ON</button>
```

Output:

- A heading
- A text paragraph
- A button

---

# Important HTML Elements

## Headings

```html
<h1>Main Title</h1>
<h2>Section Title</h2>
```

---

## Paragraph

```html
<p>This is a paragraph.</p>
```

---

## Button

```html
<button>Click Me</button>
```

---

## Images

```html
<img src="image.jpg">
```

---

## Links

```html
<a href="/LEDON">
Turn LED ON
</a>
```

The browser sends a request to ESP32 when the link is clicked.

---

# CSS (Cascading Style Sheets)

CSS controls:

- Colors
- Fonts
- Alignment
- Spacing
- Animations
- Layout

---

# Basic CSS Example

```css
body {
    background-color: #101820;
    color: white;
    text-align: center;
    font-family: Arial;
}

button {
    background-color: green;
    color: white;
    padding: 15px;
    border-radius: 10px;
}
```

---

# Complete ESP32 Webpage Example

```html
<!DOCTYPE html>
<html>

<head>
<style>

body {
    background-color: #222;
    color: white;
    text-align: center;
}

button {
    width: 150px;
    height: 50px;
    font-size: 18px;
}

</style>
</head>

<body>

<h1>ESP32 Smart Home</h1>

<p>Living Room Light</p>

<button>ON</button>
<button>OFF</button>

</body>

</html>
```

---

# Responsive Web Design

A good IoT dashboard should work on:

- Mobile phones
- Tablets
- Computers

Common practices:

- Use flexible layouts.
- Use readable font sizes.
- Keep buttons large for touch screens.

---

# JavaScript in ESP32 Web Pages

JavaScript adds interactivity.

Examples:

- Updating sensor values.
- Sending commands.
- Creating animations.
- Displaying live data.

Example:

```javascript
alert("ESP32 Connected!");
```

---

# Best Practices for IoT Dashboards

✔ Use simple layouts.

✔ Make buttons large and easy to press.

✔ Display sensor data clearly.

✔ Use suitable colors for readability.

✔ Reduce webpage size to save ESP32 memory.

---

# Real-World Dashboard Components

A professional dashboard may include:

- Temperature cards.
- Humidity graphs.
- Device switches.
- Status indicators.
- Alarm messages.
- Control buttons.

---

# Summary

HTML and CSS are essential tools for building attractive ESP32 web interfaces. By combining them with WiFi and web server programming, engineers can create complete IoT control dashboards.