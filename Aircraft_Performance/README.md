# Gradient-Enhanced Neural Networks for Aerodynamic Coefficient Prediction

This project encompasses two complementary approaches: a gradient-enhanced neural network propagating dual signals through feedforward layers, and a CNN-based approach leveraging synthetically generated airfoil imagery.

## Dataset

Both approaches utilize data from the University of Illinois at Urbana-Champaign [airfoil database](https://m-selig.ae.illinois.edu/ads/coord_database.html). This database contains geometric specifications (2D coordinate points) for numerous airfoil profiles. Cubic spline interpolation was applied to reconstruct continuous airfoil geometries from discrete points. The Xfoil software was used for labeling, taking airfoil geometries along with angle of attack and flow conditions as inputs to compute lift and drag coefficients.

Sample airfoil from the database:

![img not available](https://raw.githubusercontent.com/ndhers/My-Portfolio/main/blob/airfoil.png)

## Gradient-Enhanced Neural Network (Dual Signal Approach)

Implementation available in this [subdirectory](https://github.com/ndhers/My-Portfolio/blob/main/Aircraft_Performance/dual_cnn/).

This neural network architecture predicts both aerodynamic coefficients and their partial derivatives with respect to airfoil geometry. The additional gradient information improves performance and accelerates training convergence. The approach propagates dual signals through all network layers, enhancing the information content for both forward inference and backward gradient computation.

For detailed methodology and visualizations, refer to this [poster](https://github.com/ndhers/My-Portfolio/blob/main/Aircraft_Performance/dual_cnn/DNicolas.pdf).

## CNN-Based Computer Vision Approach

Implementation available in this [subdirectory](https://github.com/ndhers/My-Portfolio/blob/main/Aircraft_Performance/artifical_img/).

This approach generates synthetic images from airfoil coordinates using cubic spline interpolation (generation [script](https://github.com/ndhers/My-Portfolio/blob/main/Aircraft_Performance/artifical_img/CNN_Image_builder.py)). The images encode additional input parameters:

- **Angle of attack**: Encoded through airfoil rotation
- **Freestream velocity**: Encoded through pixel intensity

Using these synthetic images as inputs with Xfoil-generated coefficients as targets, this CNN approach achieved superior performance compared to the gradient-enhanced network. Training efficiency was significantly improved due to reduced parameter count from CNN weight sharing through convolutional filters.
