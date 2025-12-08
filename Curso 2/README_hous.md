# California Housing Prices: Regression & Model Diagnostics

## Project Overview
This project implements a **Deep Neural Network (DNN)** to predict housing prices in California districts using the standard Scikit-Learn dataset. 

Beyond achieving low error metrics, the primary goal of this project is to demonstrate **Model Diagnostics** and **Engineering Best Practices** following Andrew Ng's *Advanced Learning Algorithms* methodology. It focuses on analyzing **Bias vs. Variance** to determine the optimal model complexity.

## Technical Highlights
* **Data Pipeline:** Rigorous splitting into **Train (60%)**, **Cross-Validation (20%)**, and **Test (20%)** sets to ensure unbiased evaluation.
* **Preprocessing:** Feature Scaling using `StandardScaler` to facilitate Gradient Descent convergence.
* **Architecture:** Deep Dense Network with ReLU activation for non-linear regression.
* **Diagnostics:** Implementation of **Learning Curves** to detect Overfitting (High Variance) or Underfitting (High Bias).
* **Regularization:** Experimentation with **L2 Regularization** and **Dropout** layers.

## Methodology & Experiments

### 1. Baseline Model (Complex Architecture)
A deep network (3 hidden layers: 128, 64, 32 units) was trained without restrictions to establish a performance baseline and test for high variance.

### 2. Regularized Model (Hypothesis Testing)
Hypothesis: *Adding regularization might generalize better on unseen data.*
We applied:
* **L2 Regularization (Ridge):** $\lambda = 0.001$ on all dense layers.
* **Dropout:** randomly dropping 10% of neurons during training.

## Results & Critical Analysis

| Model | Test MSE | Evaluation |
| :--- | :--- | :--- |
| **Model 1 (Baseline)** | **0.2769** | **Best Performance** |
| Model 2 (Regularized) | 0.3140 | Increased Bias |

### Key Insight 
The diagnostic plots (Learning Curves) revealed that the **Baseline Model** did not suffer from significant High Variance (the validation loss tracked the training loss closely).

**Conclusion:**
Adding Regularization (Model 2) to a "healthy" model introduced unnecessary **Bias (Underfitting)**, slightly increasing the error from 0.27 to 0.31.
This empirically demonstrates that the dataset size (~20,000 samples) is sufficient to support the complexity of the Baseline Network without requiring aggressive regularization. **The Baseline Model is the optimal solution for this specific data volume.**
