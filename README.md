# Automated Airport Security Surveillance System

## 📌 Project Overview

The Automated Airport Security Surveillance System is a Computer Vision-based project designed to improve airport monitoring by detecting and identifying important objects such as passengers and luggage.

The system uses image segmentation techniques to separate foreground objects from the background and applies object detection methods using OpenCV and YOLO.

---

## 🎯 Objectives

- Detect passengers and luggage in airport surveillance images.
- Apply image segmentation techniques for object extraction.
- Reduce background noise for better detection.
- Use object detection models to identify security-related objects.
- Draw bounding boxes around detected objects.

---

## 🛠️ Technologies Used

- Python
- OpenCV
- YOLOv8
- Ultralytics
- NumPy
- Matplotlib
- Google Colab

---

## 📂 Dataset Information

### Dataset Name
Airport Security Surveillance Image Dataset

### Dataset Source
The image represents a real-world airport surveillance scenario containing passengers and luggage.

### Objects Present

- Passenger (Person)
- Luggage / Suitcase
- Airport Environment
- Background Objects

---

# 🔍 Methodology

1. Image Loading using OpenCV.
2. Threshold-Based Segmentation.
3. Contour Detection for object boundaries.
4. Region-Based Segmentation.
5. Object Extraction.
6. YOLOv8 Object Detection.
7. Bounding Box generation.

---

# 📁 Project Structure

```
Airport-Security-Surveillance-System/

├── README.md
├── people-8769300_960_720.jpg
├── Assignment.ipynb
├── requirements.txt
└── results/
```

---

# ⚙️ Installation

Clone repository:

```bash
git clone https://github.com/yourusername/Airport-Security-Surveillance-System.git
```

Install requirements:

```bash
pip install -r requirements.txt
```

---

# ▶️ How to Run

Open the notebook:

```
Assignment.ipynb
```

Run all cells to:

- Load image
- Apply segmentation
- Detect contours
- Extract objects
- Run YOLOv8 detection
- Display final output

---

# 📊 Results

| Technique | Purpose |
|---|---|
| Threshold Segmentation | Separates foreground from background |
| Contour Detection | Finds object boundaries |
| Region Segmentation | Improves extraction |
| YOLO Detection | Identifies objects |
| Bounding Boxes | Shows object locations |

---

# 📝 Observations

- Thresholding separated foreground objects successfully.
- Contours highlighted object boundaries.
- Region segmentation improved extraction.
- YOLO detected passengers and luggage.
- Bounding boxes improved visualization.

---

# 🚀 Future Improvements

- Real-time CCTV camera support.
- Multiple object tracking.
- Suspicious activity detection.
- Larger surveillance datasets.
- Advanced deep learning segmentation.

---

# 👨‍💻 Author

**Faizan Ahmed**

Course: Computer Vision

Project: Automated Airport Security Surveillance System

---

# 📜 License

This project is created for educational purposes.
