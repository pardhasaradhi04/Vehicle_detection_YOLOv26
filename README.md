# Vehicle Detection Using YOLOv26

## Overview

This project implements a Vehicle Detection System using the YOLOv26 object detection model. The system detects vehicles from traffic images and video frames and generates bounding boxes around detected vehicles.

## Objectives

* Develop a vehicle detection system.
* Train YOLOv26 on the VisDrone dataset.
* Detect vehicles such as cars, vans, trucks, and buses.
* Evaluate model performance using Precision, Recall, and mAP metrics.
* Generate bounding boxes around detected vehicles.

## Dataset

* Dataset: VisDrone
* Source: Roboflow
* Total Images Used: 2000
* Classes:

  * Car
  * Van
  * Truck
  * Bus

## Technologies Used

* Python
* OpenCV
* NumPy
* Ultralytics YOLO
* Matplotlib
* Jupyter Lab

## Training Parameters

| Parameter  | Value    |
| ---------- | -------- |
| Model      | YOLOv26n |
| Epochs     | 30       |
| Batch Size | 16       |
| Image Size | 512      |

## Performance Metrics

| Metric    | Value |
| --------- | ----- |
| Precision | 0.412 |
| Recall    | 0.302 |
| mAP50     | 0.268 |
| mAP50-95  | 0.135 |

## Project Workflow

VisDrone Dataset → Preprocessing → YOLOv26 Training → Validation → Video Frame Extraction → Vehicle Detection → Bounding Box Generation

## Results

The trained YOLOv26 model successfully detects:

* Cars
* Vans
* Trucks
* Buses

from traffic images and video frames.

## Future Scope

* Vehicle Counting
* Vehicle Tracking
* Traffic Density Estimation
* Smart Traffic Signal Systems
* Real-Time CCTV Monitoring
* Accident Detection Systems

## Author

**Gundralla Pardha Saradhi**

B.Tech Computer Science and Engineering
SASTRA Deemed University

## Validation Results

### Ground Truth Labels
![Labels Batch 0](val_batch0_labels.jpg)

### Predictions Batch 0
![Predictions Batch 0](val_batch0_pred.jpg)

### Ground Truth Labels Batch 1
![Labels Batch 1](val_batch1_labels.jpg)

### Predictions Batch 1
![Predictions Batch 1](val_batch1_pred.jpg)

## Training Curves

![Training Results](results.png)

## Confusion Matrix

![Confusion Matrix]
(confusion_matrix.png)
