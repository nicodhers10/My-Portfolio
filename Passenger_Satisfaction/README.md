# Airline Passenger Satisfaction Prediction using SVM and Tree-Based Ensembles

Full implementation available in this [notebook](https://github.com/ndhers/My-Portfolio/blob/main/Passenger_Satisfaction/Code.ipynb).

Dataset available on [Kaggle](https://www.kaggle.com/datasets/teejmahal20/airline-passenger-satisfaction).

## Methodology

The analysis follows a standard machine learning workflow: data import and cleaning, exploratory data analysis, feature selection, and model comparison. Key feature-target relationships are visualized below.

Quantitative predictors:

![img not available](https://raw.githubusercontent.com/ndhers/My-Portfolio/main/Passenger_Satisfaction/imgs/targ_dist_quant.png)

Categorical predictors:

![img not available](https://raw.githubusercontent.com/ndhers/My-Portfolio/main/Passenger_Satisfaction/imgs/targ_dist_cat.png)

## Model Comparison

Four approaches were evaluated:
- Support Vector Machine (SVM)
- Tree-based ensemble (Bagging)
- Feedforward neural network
- L1-regularized logistic regression (baseline)

Evaluation metrics include accuracy, sensitivity, and specificity. Detailed confusion matrices and metric values are provided in the full [notebook](https://github.com/ndhers/Portfolio/blob/main/Passenger_Satisfaction/Code.ipynb).

## Results

The bagging ensemble achieved optimal performance on held-out test data.

## Feature Analysis

Key predictors identified:
- **Travel type** (personal vs. business)
- **Customer type** (loyal vs. non-loyal)
- **Cabin class**

Notably, features such as flight distance and food/drink quality showed minimal predictive importance for satisfaction.

## Business Implications

These findings suggest airlines could benefit from targeted approaches based on customer segmentation—differentiating strategies for business versus leisure travelers, and focusing resources on customer segments with systematically lower satisfaction scores.
