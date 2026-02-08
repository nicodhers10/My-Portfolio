# Transformer Encoder and Bi-LSTM for ICU Mortality Prediction

This project addresses mortality prediction from irregularly-sampled ICU time series data from PhysioNet.

## Challenge: Irregularly Sampled Medical Data

Medical time series data frequently exhibits irregular sampling patterns and missing values. Patient vital signs may be measured at varying intervals depending on clinical condition and staff availability. Standard machine learning algorithms assume regularly spaced data, making direct application to irregularly sampled sequences problematic.

Implementation available in this [notebook](https://github.com/ndhers/My-Portfolio/blob/main/NLP_TimeSeries/model.ipynb).

## Preprocessing Approaches

Two preprocessing strategies were evaluated:

**Index-Based Masking:**
- Select the 50 most recent timestamps per patient (later measurements contain more predictive information)
- Missing values are masked with "-1"
- A masking layer informs the model of missing observations during training

**Uniform Padding:**
- Sequences are padded to the maximum length across all patients
- Zero-padding is applied to shorter sequences
- Padding tokens ("0") explicitly mark padded positions

## Class Imbalance Handling

The dataset exhibits class imbalance with more surviving patients. To emphasize false negatives (incorrectly predicting survival), various loss functions and classification thresholds were evaluated. The final threshold was lowered from 0.5 to 0.3 to produce more conservative predictions—probabilities above 0.3 indicate predicted non-survival.

## Model Architectures

Two architectures were compared:

**Bidirectional LSTM:**
Captures sequential dependencies through recurrent connections in both temporal directions.

**Transformer Encoder:**
Leverages self-attention mechanisms with the advantage of parallel training. The output layer was modified to produce a single survival probability.

## Results

| Model | Preprocessing | Performance |
|-------|--------------|-------------|
| Bi-LSTM | Masking | Baseline |
| Bi-LSTM | Padding | Improved |
| Transformer | Masking | Moderate |
| Transformer | Padding | **Best** |

![img not available](https://raw.githubusercontent.com/ndhers/My-Portfolio/main/NLP_TimeSeries/imgs/results.png)

The Transformer encoder with uniform padding achieved optimal performance. Padding preserved more temporal information compared to masking, and the self-attention mechanism effectively attended to relevant sequence positions for prediction despite irregular sampling intervals.
