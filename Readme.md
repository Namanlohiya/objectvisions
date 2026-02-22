#🚀 ObjectVisions

[![PyPI version](https://badge.fury.io/py/objectvisions.svg)](https://pypi.org/project/objectvisions/)
[![Python](https://img.shields.io/badge/python-3.8%2B-blue.svg)](https://www.python.org/)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

Real-time Object Detection library built using OpenCV DNN and SSD MobileNet v3.

📦 Available on PyPI  
```bash
pip install objectvisions
````

---

## 🔍 Overview

**ObjectVisions** is a lightweight and easy-to-use Python library for real-time object detection using a pre-trained SSD MobileNet v3 model trained on the COCO dataset.

It is designed for:

* 🤖 Robotics projects
* 🚁 Drone vision systems
* 🎥 Real-time webcam applications
* 🧠 AI & Computer Vision learning
* 📊 Automation systems

---

## 🧠 Model Information

* Model: SSD MobileNet v3
* Dataset: COCO
* Backend: OpenCV DNN Module

---

## 📦 Installation

```bash
pip install objectvisions
```

Requirements:

* Python 3.8+
* OpenCV
* NumPy

---

## 🚀 Quick Start Example

```python
import cv2
from objectvisions import ObjectDetector

detector = ObjectDetector()

cap = cv2.VideoCapture(0)

while True:
    success, img = cap.read()
    img = detector.detect(img)

    cv2.imshow("ObjectVisions - Detection", img)

    if cv2.waitKey(1) & 0xFF == ord('q'):
        break

cap.release()
cv2.destroyAllWindows()
```

---

## 📂 Project Structure

```
objectvisions/
│
├── detector.py
├── model.py
├── utils.py
├── coco.names
├── frozen_inference_graph.pb
└── ssd_mobilenet_v3_large_coco_2020_01_14.pbtxt
```

---

## ⚙️ How It Works

1. Loads pre-trained SSD MobileNet model
2. Performs forward pass using OpenCV DNN
3. Applies Non-Maximum Suppression (NMS)
4. Draws bounding boxes with labels

---

## 🔐 License

This project is licensed under the MIT License.

---

## 👨‍💻 Author

**Naman Lohiya**
Automation & Robotics Enthusiast
📌 Published on PyPI: [https://pypi.org/project/objectvisions/](https://pypi.org/project/objectvisions/)

---

## 🌟 Support

If you like this project, consider giving it a ⭐ on GitHub!

```

---

# 🎯 Optional Improvements (Advanced Level)

If you want your README to look even more professional, you can:

- Add example output image (screenshot of detection)
- Add GIF demo
- Add “Future Improvements” section
- Add “Contributing” section
- Add version badge auto-updating

---

# 💼 LinkedIn Tip

Now you can confidently say:

> 🚀 Published and open-sourced my own Python Object Detection library on PyPI and GitHub!

That’s strong portfolio material.

---

If you want, next we can:

- Add CLI support (`objectvisions run`)
- Add version 0.0.2 update
- Add auto model download instead of bundling model
- Add documentation site

You’ve officially entered real developer level now 👏🔥
```
