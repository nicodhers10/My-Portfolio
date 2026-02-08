# Multi-Label Chest X-Ray Classification using DenseNet121 and Vision Transformer

The implementation and analysis can be found in this [notebook](https://github.com/ndhers/My-Portfolio/blob/main/Medical_Imaging_Diagnosis/CNN-Part%201-1.ipynb). Below is an example from the dataset (patient with cardiomegaly):

![img not available](https://raw.githubusercontent.com/ndhers/My-Portfolio/main//blob/cardiomegaly.png)

This project focuses exclusively on image-based diagnosis, though future work could incorporate patient metadata (age, gender) for improved predictions.

## Data Preprocessing

The data was preprocessed with careful attention to target variable encoding. Training data was augmented while preserving semantic meaning. The dataset was partitioned into train, validation, and test sets with particular attention to preventing data leakage—ensuring that X-rays from the same patient do not appear across different splits. Patient ID tracking was essential for this purpose.

TensorFlow image data generators were employed to optimize data loading, caching, and training efficiency.

## Class Imbalance

Exploratory analysis revealed significant class imbalance across pathologies:

![img not available](https://raw.githubusercontent.com/ndhers/My-Portfolio/main/Medical_Imaging_Diagnosis/imgs/class_imb.png)

A weighted loss function was designed to address this imbalance.

## DenseNet121 Model

For the primary approach, we employed a pre-trained DenseNet121 architecture from TensorFlow (ImageNet weights), freezing the first 50 layers while fine-tuning the remainder along with an added logistic classification layer. With early stopping, convergence was achieved in 6 epochs.

The resulting ROC curve demonstrates competitive performance:

![img not available](https://raw.githubusercontent.com/ndhers/My-Portfolio/main/Medical_Imaging_Diagnosis/imgs/roc_curve.png)

The CNN model achieves an average AUC score of 0.687. We observed that certain pathologies are more readily classified, either due to larger training sample sizes or more visually distinctive diagnostic features.

## Model Interpretability

Saliency map analysis was conducted to identify which input regions drive classification decisions:

![img not available](https://raw.githubusercontent.com/ndhers/My-Portfolio/main/Medical_Imaging_Diagnosis/imgs/grad_cam.png)

Grad-CAM visualizations indicate appropriate focus on the cardiac region for cardiomegaly classification. However, SmoothGrad analysis revealed attention to lung regions rather than the heart, raising concerns about the model learning spurious correlations rather than medically sound features. Further work with additional training data and reduced layer freezing could improve generalization.

## Vision Transformer Comparison

We additionally evaluated a [Vision Transformer](https://github.com/ndhers/My-Portfolio/blob/main/Medical_Imaging_Diagnosis/VIT-Part%202-1.ipynb) using the pre-trained ViT-B/16 architecture from TensorFlow. The goal was to assess whether attention mechanisms could improve image classification performance.

![img not available](https://raw.githubusercontent.com/ndhers/My-Portfolio/main/Medical_Imaging_Diagnosis/imgs/roc_curve2.png)

The Vision Transformer demonstrated lower performance compared to DenseNet121, suggesting that the CNN architecture better captures local pixel relationships for this task.

## Conclusions

These models can serve as decision support tools for clinical practitioners. However, performance limitations and saliency analysis indicating occasional reliance on spurious features suggest they should be used with appropriate caution and clinical oversight.
