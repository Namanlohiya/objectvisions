# 🚀 ObjectVisions

[![PyPI version](https://badge.fury.io/py/objectvisions.svg)](https://pypi.org/project/objectvisions/)
[![Python](https://img.shields.io/badge/python-3.8%2B-blue.svg)](https://www.python.org/)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Downloads](https://img.shields.io/pypi/dm/objectvisions.svg)](https://pypi.org/project/objectvisions/)

**Real-time object detection made simple** — a lightweight Python library built on **OpenCV DNN** and **SSD MobileNet v3**, ready to drop into robotics, drone, and computer-vision projects with just a few lines of code.

📦 **Available on PyPI**
```bash
pip install objectvisions
```

---

## Table of Contents
- [Overview](#-overview)
- [Model Information](#-model-information)
- [Installation](#-installation)
- [Quick Start](#-quick-start-example)
- [Demo](#-demo)
- [Project Structure](#-project-structure)
- [How It Works](#️-how-it-works)
- [Future Improvements](#-future-improvements)
- [Contributing](#-contributing)
- [License](#-license)
- [Author](#-author)
- [Support](#-support)

---

## 🔍 Overview

**ObjectVisions** is a lightweight and easy-to-use Python library for real-time object detection using a pre-trained SSD MobileNet v3 model trained on the COCO dataset. It wraps the boilerplate of model loading, inference, and bounding-box drawing into a single clean API, so detection can be added to a project in minutes.

It is designed for:
- 🤖 Robotics projects
- 🚁 Drone vision systems
- 🎥 Real-time webcam applications
- 🧠 AI & computer vision learning
- 📊 Automation systems

---

## 🧠 Model Information

| Component | Details |
|---|---|
| Model | SSD MobileNet v3 (Large) |
| Dataset | COCO (80 object classes) |
| Backend | OpenCV DNN Module |
| Input | Any BGR image / video frame (OpenCV format) |
| Output | Annotated frame with bounding boxes + class labels |

---

## 📦 Installation

```bash
pip install objectvisions
```

**Requirements:**
- Python 3.8+
- OpenCV
- NumPy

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

That's it — no manual model config, no wiring up OpenCV's DNN module by hand.

---

## 🎬 Demo

> Add a screenshot or GIF of ObjectVisions detecting objects in a live webcam feed here, e.g.:
>
> `![demo](assets/demo.gif)`
>
> A short before/after (raw frame vs. annotated frame) works well for a portfolio-style README.

---

## 📂 Project Structure

```
objectvisions/
│
├── detector.py                                    # Core ObjectDetector class
├── model.py                                       # Model loading & config
├── utils.py                                       # Helper functions (NMS, drawing, etc.)
├── coco.names                                     # COCO class labels
├── frozen_inference_graph.pb                      # Pre-trained model weights
└── ssd_mobilenet_v3_large_coco_2020_01_14.pbtxt   # Model architecture config
```

---

## ⚙️ How It Works

1. **Load** — Loads the pre-trained SSD MobileNet v3 model and COCO class labels.
2. **Infer** — Performs a forward pass on each frame using OpenCV's DNN module.
3. **Filter** — Applies Non-Maximum Suppression (NMS) to remove duplicate/overlapping detections.
4. **Annotate** — Draws bounding boxes and class labels directly onto the frame, returned ready to display or save.

```
Frame → DNN Forward Pass → Confidence Filtering → NMS → Bounding Boxes + Labels
```

---

## 🔮 Future Improvements

- [ ] CLI support (`objectvisions run --source 0`)
- [ ] Auto model download instead of bundling weights in the package
- [ ] Configurable confidence/NMS thresholds via the public API
- [ ] Support for custom-trained models beyond COCO
- [ ] Dedicated documentation site
- [ ] Version 0.0.2 release with the above improvements

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Commit your changes: `git commit -m "Add your feature"`
4. Push to the branch: `git push origin feature/your-feature`
5. Open a Pull Request

If you spot a bug or have an idea for improvement, feel free to open an issue.

## 👨‍💻 Author

**Naman Lohiya**
Automation & Robotics Enthusiast

📌 Published on PyPI: [objectvisions](https://pypi.org/project/objectvisions/)

---

## 🌟 Support

If you find this project useful, consider giving it a ⭐ on GitHub — it helps others discover it too!
