# Grayscale Image Colorization using Autoencoders and ResNet50

The implementation can be found in this [notebook](https://github.com/ndhers/My-Portfolio/blob/main/Image_Colorization/code.ipynb). The notebook follows a logical sequential structure.

## Dataset

The data comes from the Chinese University of Hong Kong's CelebA dataset, available [here](https://mmlab.ie.cuhk.edu.hk/projects/CelebA.html), containing approximately 200,000 color images of celebrity faces:

![img not available](https://raw.githubusercontent.com/ndhers/My-Portfolio/main/Image_Colorization/imgs/example2.png)

TensorFlow Dataset functionalities were employed to optimize data loading, augmentation, and training. Images are converted from RGB to CIELAB color space, where the L channel (light intensity) serves as input and the a,b channels as target variables:

![img not available](https://raw.githubusercontent.com/ndhers/My-Portfolio/main/Image_Colorization/imgs/example3.png)

Data augmentation was applied to increase training variance while preserving semantic meaning.

## Custom Autoencoder Architecture

The first model was built and trained from scratch. Due to computational constraints, the architecture was kept relatively compact. Inspired by Iizuka et al. ([SIGGRAPH 2016](https://dl.acm.org/doi/abs/10.1145/2897824.2925974)), the model follows an autoencoder structure with modifications for colorization:

- Output layer produces 2-channel images (a and b channels)
- Tanh activation scales output to [-1,1] to match target variable range
- Skip connections improve gradient flow and preserve semantic information from input

![img not available](https://raw.githubusercontent.com/ndhers/My-Portfolio/main/Image_Colorization/imgs/architecture.png)

Note: Dimensions in the diagram are approximate; refer to the [notebook](https://github.com/ndhers/My-Portfolio/blob/main/Image_Colorization/code.ipynb) for precise specifications.

## ResNet50 Transfer Learning

The second approach leverages a pre-trained ResNet50 model (ImageNet weights). Input and output dimensions were adjusted while freezing most upstream layers to adapt the model for colorization.

## Results

Both models achieved comparable validation performance. The custom autoencoder was selected for evaluation on held-out test data. The model generally captures dominant colors well, though predicted colors tend to be less saturated than ground truth. This can be attributed to model and training data size constraints, as well as the loss function's tendency to favor desaturated predictions.

Example outputs comparing ground truth to predictions:

![img not available](https://raw.githubusercontent.com/ndhers/My-Portfolio/main/Image_Colorization/imgs/cnn1_output.png)

![img not available](https://raw.githubusercontent.com/ndhers/My-Portfolio/main/Image_Colorization/imgs/cnn1_output2.png)
