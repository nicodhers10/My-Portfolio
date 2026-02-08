# YOLOv5-Based Barcode Detection and Decoding Pipeline

This project implements an end-to-end system for automated product identification through barcode detection and decoding.

## Motivation

The goal was to develop a workflow enabling product database queries without requiring SQL expertise. Users can submit product images, and the system automatically localizes barcodes, extracts encoded information, and retrieves corresponding product data.

Implementation available in this [notebook](https://github.com/ndhers/My-Portfolio/blob/main/Bar_Code/bar_code_nb.ipynb).

## Object Detection with YOLOv5

We employed the YOLOv5 architecture, available on [GitHub](https://github.com/ultralytics/yolov5), for barcode localization.

The model was trained on a labeled dataset of products with barcode annotations following YOLO target conventions. The dataset is publicly available on [Kaggle](https://www.kaggle.com/datasets/whoosis/barcode-detection-annotated-dataset).

## Inference Pipeline

The trained model weights enable inference on arbitrary input images. Example input image:

![img not available](https://raw.githubusercontent.com/ndhers/My-Portfolio/main/blob/test_original.jpg)

Segmentation output with detected barcode region:

![img not available](https://raw.githubusercontent.com/ndhers/My-Portfolio/main/blob/test.jpg)

## Barcode Decoding

Following detection, the [PyZbar](https://pypi.org/project/pyzbar/) library extracts the encoded character sequence from the localized barcode region. This sequence can then be used for database lookup to retrieve associated product information.
