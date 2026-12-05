# Real-Time-Vision-Based-PPE-Compliance-Monitoring
# **Intelligent PPE Compliance & Spatial Safety Monitoring System**

[![Python](https://img.shields.io/badge/python-3.10%2B-blue.svg)](https://www.python.org/) 
[![YOLOv11](https://img.shields.io/badge/Ultralytics-YOLO11n-orange)](https://github.com/ultralytics/ultralytics) 
[![RT-DETR](https://img.shields.io/badge/Transformer-RT--DETR-red)](https://github.com/ultralytics/ultralytics)

An end-to-end real-time computer vision framework designed to monitor Personal Protective Equipment (PPE) compliance (protective **helmets** and **safety vests**) in heavy industrial or construction environments. The system integrates advanced object detection, multi-object tracking, and automated spatial boundary logic to raise localized threat alerts.

---

## **📌 Features**
* **Unified Multi-Dataset Processing**: Standardizes and merges annotations from disparate safety datasets into a clean, 5-class target schema.
* **State-of-the-Art Model Benchmark**: Evaluates and compares convolutional-based (**YOLO11n**) and transformer-based (**RT-DETR-l**) models under identical test sets.
* **Multi-Object Tracking (MOT)**: Leverages **ByteTrack** to ensure temporal stability and persistent IDs across frames.
* **Geofenced Danger Zone Logic**: Uses polygon-containment algorithms (`cv2.pointPolygonTest`) to detect boundary crossings.
* **Temporal Violation Detection**: Triggers alerts only if a tracking ID violates PPE rules inside the danger zone for a continuous duration of **≥ 3.0 seconds**, eliminating transient false-positive alarms.

---

## **📊 Dataset Structure**
The system automatically parses and unifies coordinates into **5 core classes**:
`[0: person, 1: helmet, 2: no-helmet, 3: vest, 4: no-vest]`

```
PPE_Final/
├── data.yaml
├── images/
│   ├── train/  (900 images)
│   ├── val/    (319 images)
│   └── test/   (90 images)
└── labels/
    ├── train/
    ├── val/
    └── test/
```

---

## **📈 Model Benchmarking Results**
Evaluation performed on an unseen **90-image test set** using a **Tesla T4 GPU**:

| Model | Precision | Recall | mAP50 | mAP50-95 | Speed (FPS) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **YOLO11n** | 0.5824 | 0.7165 | 0.6633 | 0.3227 | **55.72** |
| **RT-DETR-l** | **0.6561** | **0.7878** | **0.7407** | **0.3629** | 21.67 |

* **Accuracy Winner**: **RT-DETR-l** achieves higher overall accuracy (+7.7% mAP50 improvement) due to its hybrid scale encoder and self-attention mechanism.
* **Speed Winner**: **YOLO11n** provides excellent real-time execution speeds of **55.72 FPS** making it ideal for edge deployment.

---

## **🛠️ Installation & Setup**

### **Prerequisites**
```bash
pip install ultralytics opencv-python matplotlib pandas pyyaml
```

---

## **🚀 Quick Start**

### **1. Model Training**
```python
from ultralytics import YOLO, RTDETR

# Train YOLO11n
yolo_model = YOLO("yolo11n.pt")
yolo_model.train(data="/path/to/data.yaml", epochs=10, imgsz=640, batch=8, device=0)

# Train RT-DETR-l
rtdetr_model = RTDETR("rtdetr-l.pt")
rtdetr_model.train(data="/path/to/data.yaml", epochs=10, imgsz=640, batch=2, device=0)
```

### **2. Running the Real-Time Pipeline**
Execute the tracking and danger-zone monitoring loop:
```python
# Run the Python monitoring script containing ByteTrack and 3-second violation logic
python ppe_monitoring_pipeline.py --video /content/video.mp4 --model /content/PPE_Results/YOLO11n/weights/best.pt
```

---

## **🛡️ Real-Time Monitoring & Threat Alert Logic**

* **Danger Zone Boundary**: Defined dynamically via a normalized four-point polygon coordinate system.
* **Bbox-Association**: Safety gear boxes are linked to their corresponding parent `person` by performing an overlap-containment check.
* **Alert Logs Example**:
  ```text
  [INFO] Processing Frame 120...
  ALERT: Worker 3 has PPE violation for over 3 seconds!
  ALERT: Worker 1 has PPE violation for over 3 seconds!
  ```

---

## **🎥 Output Visualization**
The output is saved to `/content/PPE_Results/PPE_Monitoring_Compressed.mp4`. The processed frames show:
* **Green Box**: Compliant staff outside or inside the safety zone (`Worker OK`).
* **Orange Box**: Non-compliant staff outside the danger zone.
* **Blinking Red Box**: Non-compliant staff inside the danger zone for more than 3 seconds (`PPE VIOLATION`).
