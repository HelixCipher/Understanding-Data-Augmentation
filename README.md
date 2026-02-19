# Data Augmentation: A Practical Guide

A Jupyter notebook demonstrating the impact of data augmentation on neural network training using ResNet18 on the CIFAR-10 dataset.

## Overview

This notebook provides a hands-on educational experience showing how data augmentation improves model performance. It trains the same ResNet18 model twice - once without augmentation and once with augmentation - to directly compare the results.

## What You'll Learn

- What data augmentation is and why it matters in machine learning.

- How to implement data augmentation in PyTorch.

- The real trade-offs of using data augmentation.

- When to use augmentation and when to avoid it.

- Understanding training decisions (optimizer, learning rate, early stopping).

## The Experiment

### Models Used

- **ResNet18**: A popular convolutional neural network with 18 layers.

- ResNet uses "skip connections" that help with training deeper networks.

### Dataset

- **CIFAR-10**: 60,000 32x32 color images in 10 classes.

- Classes: airplane, automobile, bird, cat, deer, dog, frog, horse, ship, truck.

### Augmentations Used

1. **Random Horizontal Flip**: Flips images left-to-right.

2. **Random Crop with Padding**: Creates variations in object position.

3. **Normalization**: Standardizes pixel values.

### Why These Augmentations?

- CIFAR-10 images are small (32x32 pixels).

- Aggressive augmentations can distort images beyond recognition.

- These augmentations preserve the label while adding useful variations.

## Results

### Without Data Augmentation

- **Final Test Accuracy**: 89.47%.

- **Best Epoch**: 93.

- **Training Time**: 30.39 minutes.

### With Data Augmentation

- **Final Test Accuracy**: 95.17%.

- **Best Epoch**: 99.

- **Training Time**: 31.13 minutes.

### Improvement

- **Absolute Improvement**: +5.70 percentage points.

- **Relative Improvement**: 6.4%.

- **Benchmark Comparison**: Exceeded the standard CIFAR-10 benchmark of 93.02%.

### Key Findings

1. Data augmentation provided a accuracy improvement (+5.70%).

2. Training time was nearly identical (~30.39 and ~31.13 minutes for both, 44.54s difference).

3. The augmented model generalizes better (less overfitting).

4. Early stopping did not trigger - both models improved throughout training.

## Requirements

```
Python 3.8+
PyTorch
torchvision
numpy
matplotlib
tqdm
```

Install dependencies:
```bash
pip install -r requirements.txt
```

## Running the Notebook

1. Clone or download this repository.

2. Open `data-augmentation.ipynb` in Jupyter Notebook or JupyterLab.

3. Run cells in order (Shift+Enter).

4. The notebook includes detailed markdown explanations for each step.


Expected runtime: Approximately 30-31 minutes on GPU (longer on CPU).

## Project Structure

```
Data-Augmentation/
├── data-augmentation.ipynb          # Main notebook with all code and explanations
├── README.md           # This file
├── requirements.txt    # Python dependencies
└── (generated files)   # Model weights saved during training
    ├── best_model_no_aug.pth
    └── best_model_aug.pth
```

## Technical Details

### Hyperparameters

- **Optimizer**: SGD with momentum=0.9

- **Learning Rate**: 0.1 with cosine annealing

- **Weight Decay**: 5e-4

- **Batch Size**: 128

- **Max Epochs**: 100

- **Early Stopping Patience**: 15

### Why These Choices?

- **SGD with momentum**: Often reaches better final accuracy on image classification.

- **Cosine annealing**: Provides smooth learning rate decay compared to step decay.

- **Weight decay**: Helps prevent overfitting.

- **Batch size 128**: Standard choice for CIFAR-10, balances speed and stability.

## Educational Topics Covered

1. **Overfitting**: Why models memorize training data instead of learning patterns.

2. **Generalization**: How models perform on unseen data.

3. **Regularization**: Techniques to prevent overfitting.

4. **Bias-Variance Tradeoff**: The balance between underfitting and overfitting.

5. **Early Stopping**: Preventing wasted compute on diminishing returns.

## Conclusions

Data augmentation is a powerful technique that:

- Significantly improves model accuracy without requiring more data.

- Adds minimal computational overhead.

- Helps models generalize better to real-world scenarios.

- Is essential when training data is limited.

However, it is not magic - it has trade-offs and must be applied thoughtfully based on the specific problem domain.

---

## Acknowledgments

- CIFAR-10 dataset by Alex Krizhevsky.

- ResNet architecture by He et al.

- Benchmark reference: pytorch-cifar repository.

---

## License & Attribution

This project is licensed under the **Creative Commons Attribution 4.0 International (CC BY 4.0)** license.

You are free to **use, share, copy, modify, and redistribute** this material for any purpose (including commercial use), **provided that proper attribution is given**.

### Attribution requirements

Any reuse, redistribution, or derivative work **must** include:

1. **The creator’s name**: `HelixCipher`
2. **A link to the original repository**:  
   https://github.com/HelixCipher/data-augmentation
3. **An indication of whether changes were made**
4. **A reference to the license (CC BY 4.0)**

#### Example Attribution

> This work is based on *Understanding Data Augmentation* by `HelixCipher`.  
> Original source: https://github.com/HelixCipher/data-augmentation
> Licensed under the Creative Commons Attribution 4.0 International (CC BY 4.0).

You may place this attribution in a README, documentation, credits section, or other visible location appropriate to the medium.

Full license text: https://creativecommons.org/licenses/by/4.0/


---

## Disclaimer

This project is provided **“as—is”**. The author accepts no responsibility for how this material is used. There is **no warranty** or guarantee that the scripts are safe, secure, or appropriate for any particular purpose. Use at your own risk.

see [DISCLAIMER.md](./DISCLAIMER.md) for full terms. Use at your own risk.