# Waste Detection Using CNN and YOLO

## Overview

Waste Detection Using CNN and YOLO is a computer vision project designed to automate solid waste classification and support efficient waste segregation.

The system uses advanced object detection models from the YOLO family to identify and classify waste materials into six categories:

- Cardboard
- Glass
- Metal
- Paper
- Plastic
- Trash

The goal of the project is to improve recycling efficiency, reduce manual sorting effort, and contribute to smarter waste management systems.

---

## Features

- Real-time waste detection from images
- Classification into six waste categories
- Comparative analysis of YOLOv8, YOLOv9, and YOLOv10
- Flask-based web application
- Automated waste segregation support
- High-speed object detection with deep learning

---

## Models Used

### YOLOv8

YOLOv8 provides strong overall detection performance with high precision and recall across most waste categories.

### YOLOv9

YOLOv9 introduces architectural improvements focused on efficient feature aggregation and enhanced gradient flow.

### YOLOv10

YOLOv10 offers improved efficiency and robust object detection performance while maintaining real-time capabilities.

---

## Dataset

The dataset contains labeled images belonging to six waste categories:

- Cardboard
- Glass
- Metal
- Paper
- Plastic
- Trash

Preprocessing steps include:

- Image resizing to 640 × 640
- Pixel normalization
- Data augmentation
- Object annotation for training

---

## Results

| Model | mAP@0.5 |
|---------|---------|
| YOLOv8 | 94.2% |
| YOLOv9 | 78.8% |
| YOLOv10 | 92.6% |

YOLOv8 achieved the highest overall detection performance, while YOLOv10 provided a strong balance between accuracy and efficiency.

---

## Technology Stack

- Python
- YOLOv8
- YOLOv9
- YOLOv10
- OpenCV
- Flask
- NumPy
- Matplotlib

---

## Applications

- Smart waste management systems
- Automated recycling centers
- Municipal waste segregation
- Environmental monitoring
- Smart city infrastructure

---

## Future Improvements

- Expand dataset diversity
- Improve detection of difficult waste categories
- Add video stream detection support
- Deploy on edge devices
- Integrate with smart recycling systems
