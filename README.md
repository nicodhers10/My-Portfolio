# Machine Learning Portfolio

This portfolio presents a curated collection of projects spanning machine learning, computer vision, natural language processing, and scientific computing. The work demonstrates expertise in modern deep learning architectures including Vision Transformers (ViT), convolutional neural networks, and transformer-based sequence models.

This work draws on a foundation in Mechanical Engineering (B.Eng., McGill University) and Computational Science & Engineering (M.S., Harvard University), enabling interdisciplinary approaches that bridge physical modeling with modern machine learning.

For collaboration inquiries: [LinkedIn](https://www.linkedin.com/in/nicolas-dhers/)

# Table of Contents
1. [Deep Learning: Computer Vision](#deep-learning-computer-vision)
2. [Deep Learning: NLP](#deep-learning-nlp)
3. [Machine Learning](#machine-learning)
4. [Data Analysis](#data-analysis)
5. [Python Package for Automatic Differentiation](#python-package-for-automatic-differentiation)

## Deep Learning: Computer Vision

### [Multi-Label Chest X-Ray Classification using DenseNet121 and Vision Transformer](https://github.com/ndhers/My-Portfolio/tree/main/Medical_Imaging_Diagnosis)

![img not available](https://raw.githubusercontent.com/ndhers/My-Portfolio/main//blob/cardiomegaly.png)

This project addresses multi-label pathology classification from chest X-ray images. We implement transfer learning using DenseNet121 and Vision Transformer (ViT-B/16) architectures pretrained on ImageNet, employing weighted loss functions to address class imbalance. Model interpretability is analyzed through Grad-CAM and SmoothGrad saliency visualizations, revealing that models occasionally rely on spurious correlations rather than medically relevant features.

Implementation available [here](https://github.com/ndhers/My-Portfolio/tree/main/Medical_Imaging_Diagnosis).

### [Grayscale Image Colorization using Autoencoders and ResNet50](https://github.com/ndhers/My-Portfolio/tree/main/Image_Colorization)

![img not available](https://raw.githubusercontent.com/ndhers/My-Portfolio/main/Image_Colorization/imgs/example.png)

This project investigates neural network architectures for automatic colorization of grayscale images. We implement a custom autoencoder with skip connections operating in CIELAB color space, inspired by Iizuka et al. (SIGGRAPH 2016). A ResNet50-based transfer learning approach serves as baseline comparison. Applications include historical image restoration and enhancement of monochromatic visual data.

Implementation available [here](https://github.com/ndhers/My-Portfolio/tree/main/Image_Colorization).


### [Gradient-Enhanced Neural Networks for Aerodynamic Coefficient Prediction](https://github.com/ndhers/My-Portfolio/tree/main/Aircraft_Performance)

![img not available](https://raw.githubusercontent.com/ndhers/My-Portfolio/main/blob/airfoil.png)

This project explores deep learning approaches for aerodynamic coefficient prediction, addressing computational bottlenecks in high-fidelity CFD simulation. We develop gradient-enhanced neural networks that jointly predict lift and drag coefficients with their geometric sensitivities, achieving significant speedup over traditional methods. Additionally, CNN-based approaches using synthetically generated airfoil imagery demonstrate effective geometry encoding for aerodynamic performance estimation.

Implementation available [here](https://github.com/ndhers/My-Portfolio/tree/main/Aircraft_Performance).


### [YOLOv5-Based Barcode Detection and Decoding Pipeline](https://github.com/ndhers/My-Portfolio/tree/main/Bar_Code)

![img not available](https://raw.githubusercontent.com/ndhers/My-Portfolio/main/blob/barcode.png)

This project implements an end-to-end barcode detection and decoding pipeline. YOLOv5 performs object localization to identify barcode regions in unconstrained images, followed by PyZbar for barcode extraction and decoding. The system enables automated product identification without requiring database query expertise.

Implementation available [here](https://github.com/ndhers/My-Portfolio/tree/main/Bar_Code).


## Deep Learning: NLP

### [Transformer Encoder and Bi-LSTM for ICU Mortality Prediction](https://github.com/ndhers/My-Portfolio/tree/main/NLP_TimeSeries/)

![img not available](https://raw.githubusercontent.com/ndhers/My-Portfolio/main/NLP_TimeSeries/imgs/transformer.png)

This project addresses mortality prediction from irregularly-sampled ICU time series data. We compare Bidirectional LSTM and Transformer encoder architectures, employing NLP-inspired preprocessing including sequence padding and masking strategies to handle variable-length patient records. The Transformer architecture demonstrates superior performance, with self-attention mechanisms effectively capturing temporal dependencies despite irregular sampling intervals.

Implementation available [here](https://github.com/ndhers/My-Portfolio/tree/main/NLP_TimeSeries/).

## Machine Learning

### [Spotify Playlist Popularity Prediction using Ensemble Methods](https://github.com/ndhers/My-Portfolio/tree/main/Spotify_Playlist)

![img not available](https://raw.githubusercontent.com/ndhers/My-Portfolio/main/blob/spotify.png)

This project investigates predictive modeling of Spotify playlist popularity using ensemble learning methods. We compare AdaBoost, Random Forest, and L1-regularized logistic regression (Lasso) for classification, addressing significant class imbalance through downsampling strategies. Feature importance analysis reveals that playlist engagement metrics (e.g., number of edits) serve as stronger predictors than aggregate audio features.

Implementation available [here](https://github.com/ndhers/My-Portfolio/tree/main/Spotify_Playlist).

### [Airline Passenger Satisfaction Prediction using SVM and Tree-Based Ensembles](https://github.com/ndhers/My-Portfolio/tree/main/Passenger_Satisfaction)

![img not available](https://raw.githubusercontent.com/ndhers/My-Portfolio/main//blob/satisfaction.jpeg)

This project applies supervised learning methods to predict airline passenger satisfaction from flight and customer attributes. We benchmark Support Vector Machines (SVM), gradient-boosted tree ensembles, and feedforward neural networks against L1-regularized logistic regression baselines. Analysis reveals that travel type and customer loyalty are stronger predictors than flight-specific features such as distance.

Implementation available [here](https://github.com/ndhers/My-Portfolio/tree/main/Passenger_Satisfaction).

## Data Analysis

### [Due Diligence Analysis for Fast-Food Chain Investment](https://github.com/ndhers/My-Portfolio/blob/main/Due_Diligence/)

![img not available](https://raw.githubusercontent.com/ndhers/My-Portfolio/main//blob/due_dil.png)

This project presents a quantitative analysis framework for evaluating nine American fast-food restaurant chains using transaction-level data. Through examination of market share metrics, customer overlap analysis, and cohort-based retention modeling, we derive data-driven investment recommendations.

The corresponding code and documentation can be found [here](https://github.com/ndhers/My-Portfolio/tree/main/Due_Diligence).

## [Python Package for Automatic Differentiation](https://github.com/ndhers/My-Portfolio/blob/main/Automatic_Differentiation/)

![img not available](https://raw.githubusercontent.com/ndhers/My-Portfolio/main//blob/full_graph.png)

This project implements a production-quality automatic differentiation library supporting both forward and reverse mode computation. The `autodiff` package provides foundational infrastructure for gradient-based optimization in neural network training through backpropagation. Implementation follows software engineering best practices for package development.

Complete documentation is available [here](https://github.com/ndhers/My-Portfolio/blob/main/Automatic_Differentiation/docs/documentation.md).
