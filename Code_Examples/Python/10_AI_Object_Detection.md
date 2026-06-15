# AI Object Detection with OpenCV

```python
import cv2

model = cv2.dnn.readNet(
    "model.weights",
    "model.cfg"
)

classes = ["person", "car", "dog"]

image = cv2.imread("image.jpg")

blob = cv2.dnn.blobFromImage(
    image,
    1 / 255,
    (416, 416),
    swapRB=True
)

model.setInput(blob)

outputs = model.forward()

print("Objects Detected")
```