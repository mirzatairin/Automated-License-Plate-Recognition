Automated License Plate Recognition (ALPR)

An end-to-end **Automatic License Plate Recognition (ALPR)** system built using **YOLOv8** and **EasyOCR**.
This project detects vehicle license plates from images, crops the detected region, and extracts the plate text using Optical Character Recognition (OCR).
[The project was built as a part of my undergraduate thesis]

---

## Features

* License plate detection using **YOLOv8**
* Automatic cropping of detected license plates
* OCR-based text extraction using **EasyOCR**
* Visualization of detection results
* Google Colab friendly workflow
* Custom training support with Roboflow datasets

---

## Technologies Used

* Python
* YOLOv8 (`ultralytics`)
* EasyOCR
* OpenCV
* Matplotlib
* Roboflow
* Google Colab

---

## Project Workflow

```text
Input Vehicle Image
        ↓
YOLOv8 License Plate Detection
        ↓
Crop Detected Plate
        ↓
Image Preprocessing
        ↓
EasyOCR Text Recognition
        ↓
Extracted License Plate Number
```

---

## 📸 Example Pipeline

### 1. Vehicle Image Upload

The system accepts a vehicle image for processing.

### 2. License Plate Detection

YOLOv8 detects the license plate region using a custom-trained model.

### 3. Plate Cropping

The detected plate area is cropped automatically.

### 4. OCR Recognition

EasyOCR extracts text from the cropped plate image.

---

## 📁 Dataset

The project uses a custom **license plate detection dataset** downloaded from **Roboflow** in YOLOv8 format.

Dataset includes:

* Vehicle images
* Bounding box annotations
* YOLO-compatible labels

---

## 🚀 Installation

Clone the repository:

```bash
git clone https://github.com/mirzatairin/Automated-License-Plate-Recognition.git
cd Automated-License-Plate-Recognition
```

Install dependencies:

```bash
pip install ultralytics roboflow easyocr opencv-python matplotlib
```

---

## ▶️ Running the Project

### Step 1 — Load YOLOv8 Model

```python
from ultralytics import YOLO

model = YOLO("yolov8n.pt")
```

---

### Step 2 — Train the Model

```python
model.train(
    data="data.yaml",
    epochs=8,
    imgsz=640,
    batch=8
)
```

---

### Step 3 — Run Inference

```python
results = model("test_image.jpg")
results[0].show()
```

---

### Step 4 — OCR Recognition

```python
import easyocr

reader = easyocr.Reader(['en'])
result = reader.readtext("plate_0.jpg")
print(result)
```

---

## 📊 Model Details

| Component         | Description  |
| ----------------- | ------------ |
| Detection Model   | YOLOv8n      |
| OCR Engine        | EasyOCR      |
| Framework         | PyTorch      |
| Training Platform | Google Colab |

---

## 📷 Output

The system outputs:

* Detected license plate bounding boxes
* Cropped plate images
* Extracted plate text

Example:

```text
Detected Plate: DHAKA-12345
```

---

## 🎯 Future Improvements

* Real-time video stream detection
* Multi-vehicle tracking
* Higher OCR accuracy
* Support for Bangladeshi license plate formats
* Deployment using Flask or FastAPI
* Edge deployment on Raspberry Pi / Jetson Nano

---

## 📚 Learning Objectives

This project demonstrates practical implementation of:

* Object Detection
* Computer Vision
* OCR Pipelines
* Deep Learning-based Detection Systems
* End-to-End AI Application Development

---

## 👨‍💻 Author

**Rin**
Computer Science & Engineering Graduate
Interested in AI, Machine Learning, and Computer Vision

GitHub:
[Automated-License-Plate-Recognition Repository](https://github.com/mirzatairin/Automated-License-Plate-Recognition?utm_source=chatgpt.com)

---

## ⭐ Acknowledgements

* [Ultralytics YOLOv8](https://github.com/ultralytics/ultralytics?utm_source=chatgpt.com)
* [EasyOCR](https://github.com/JaidedAI/EasyOCR?utm_source=chatgpt.com)
* [Roboflow](https://roboflow.com/?utm_source=chatgpt.com)
* [OpenCV](https://opencv.org/?utm_source=chatgpt.com)
