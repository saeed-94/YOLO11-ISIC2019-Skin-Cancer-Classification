<div align="center">

# 🩺 Skin Cancer Classification using YOLO11

Deep Learning-based Multi-class Skin Lesion Classification using the ISIC 2019 Dataset

![Python](https://img.shields.io/badge/Python-3.12-blue?logo=python)
![PyTorch](https://img.shields.io/badge/PyTorch-2.x-red?logo=pytorch)
![Ultralytics](https://img.shields.io/badge/Ultralytics-YOLO11-success)
![License](https://img.shields.io/badge/License-MIT-blue)

</div>

---

🇮🇷 Persian version: [README_FA.md](README_FA.md)

---

# Overview

This project presents a deep learning approach for multi-class skin cancer classification using the **YOLO11 Classification** model from Ultralytics.

The model was trained on the **ISIC 2019 Challenge Dataset**, which contains dermoscopic images of eight different skin lesion categories. Transfer learning was employed to improve classification performance while reducing training time.

The objective of this project is to develop an accurate and efficient computer-aided diagnosis (CAD) system for automatic skin lesion classification.

---

# Features

- YOLO11 Classification Model
- Transfer Learning
- PyTorch + Ultralytics
- ISIC 2019 Dataset
- Medical Image Classification
- Confusion Matrix
- Normalized Confusion Matrix

---

# Dataset

**Dataset:** ISIC 2019 Challenge

Number of Classes: **8**

| Class | Description |
|--------|-------------|
| AK | Actinic Keratosis |
| BCC | Basal Cell Carcinoma |
| BKL | Benign Keratosis |
| DF | Dermatofibroma |
| MEL | Melanoma |
| NV | Melanocytic Nevus |
| SCC | Squamous Cell Carcinoma |
| VASC | Vascular Lesion |

Training Images: **20,264**

Validation Images: **5,067**

---

# Model

Model:

```text
YOLO11s-cls
```

Training Configuration

| Parameter | Value |
|-----------|-------|
| Epochs | 50 |
| Image Size | 224 × 224 |
| Batch Size | 32 |
| Optimizer | AdamW |
| Learning Rate | 0.001 |
| Scheduler | Cosine LR |
| Mixed Precision | AMP |
| Early Stopping | 10 |
| Transfer Learning | Yes |

---

# Performance

| Metric | Value |
|---------|------:|
| Top-1 Accuracy | **82.42%** |
| Top-5 Accuracy | **99.68%** |

---



Green titles indicate correct predictions while red titles indicate incorrect classifications.

---

# Confusion Matrix

<p align="center">
<img src="results/confusion_matrix.png" width="48%">
<img src="results/confusion_matrix_normalized.png" width="48%">
</p>

---

# Project Structure

```text
YOLO11-ISIC2019-Skin-Cancer-Classification
│
├── notebooks/
│   └── Skin_Cancer_Classification.ipynb
│
├── models/
│   └── best.pt
│
├── results/
│   ├── confusion_matrix.png
│   ├── confusion_matrix_normalized.png
│
├── requirements.txt
├── LICENSE
├── README.md
└── README_FA.md
```

---

# Installation

```bash
git clone https://github.com/your-username/YOLO11-ISIC2019-Skin-Cancer-Classification.git

cd YOLO11-ISIC2019-Skin-Cancer-Classification

pip install -r requirements.txt
```

---

# Training

```python
from ultralytics import YOLO

model = YOLO("yolo11s-cls.pt")

model.train(
    data="dataset_melanoma",
    epochs=50,
    imgsz=224,
    batch=32,
    optimizer="AdamW"
)
```

---

# Notes
- Please download the dataset from the official ISIC website before training.
- The trained `best.pt` model is included for inference and evaluation.

---

# License

This project is released under the MIT License.

---

# Author

**Saeed Ghorbani**

M.Sc. in Electronic Integrated Circuits Engineering  
B.Sc. in Bioelectric Engineering

Interests:

- Medical AI
- Computer Vision
- Deep Learning
- Medical Image Analysis
- Quantum-dot Cellular Automata (QCA)
