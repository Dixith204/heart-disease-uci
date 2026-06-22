# 🏥 Phase 1: Tabular Machine Learning Baseline

This directory contains the foundational machine learning pipeline for predicting cardiovascular risk metrics using structured clinical data. It establishes a robust, leak-free preprocessing baseline before moving toward unstructured textual clinical NLP tasks.

## 📊 Dataset & Pipeline Architecture
The model utilizes a standard patient diagnostic matrix (184 test samples) containing key physiological metrics such as age, resting blood pressure, cholesterol levels, and maximum heart rate achieved.

**Pipeline Engineering Highlights:**
* **Zero-Leakage Scaler:** Handled numerical normalization strictly after training-validation splits to guarantee no diagnostic signal leakage.
* **Algorithmic Evaluation:** Compared a parametric model (**Logistic Regression**) against a non-parametric baseline (**Decision Tree Classifier**).

---

## 📈 Model Performance & Evaluation Matrix

The final classification metrics on the unseen test partition are detailed below:

### 1. Confusion Matrix (Logistic Regression)
```text
               Predicted Healthy (0)    Predicted Sick (1)
Actual Healthy         [  64  ]                 [  18  ]
Actual Sick            [  11  ]                 [  91  ]