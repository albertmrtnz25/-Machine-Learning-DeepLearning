# Fashion MNIST Image Classifier using TensorFlow


## Project Overview
This project implements a **Multi-Class Classification Neural Network** to identify clothing articles from the Fashion MNIST dataset. 

Unlike standard implementations, this project focuses on **numerical stability** and **model diagnostics**, applying best practices for deep learning production environments.

## Technical Highlights
* **Architecture:** Deep Neural Network (DNN) with 2 hidden layers (ReLU activation).
* **Numerical Stability:** Implementation of **Logits** combined with `SparseCategoricalCrossentropy` to prevent round-off errors in softmax calculations.
* **Optimization:** Adam Optimizer with adaptive learning rates.
* **Diagnostics:** Bias vs. Variance analysis using Learning Curves.

## Model Architecture
| Layer (Type) | Output Shape | Param # | Activation |
| :--- | :--- | :--- | :--- |
| Flatten | (None, 784) | 0 | - |
| Dense | (None, 128) | 100,480 | ReLU |
| Dense | (None, 64) | 8,256 | ReLU |
| Dense (Output) | (None, 10) | 650 | Linear (Logits) |

## Results & Performance
The model achieves an accuracy of **87.31%** on the test set.

* **Training Loss vs Validation Loss:** The curves converge, indicating no significant overfitting.
* **Test Accuracy:** 87.31%
