# 📘 Day 4: Classification – Logistic Regression

As part of my **#10DaysOfML** journey, today I worked on **Logistic Regression** – one of the most popular algorithms for **binary classification**.

---

## 📌 What is Logistic Regression?

Despite the name, **Logistic Regression** is used for **classification**, not regression.  
It predicts **probabilities** of an instance belonging to a class and then maps them to binary outcomes (0 or 1).

### 🔹 How it Works
- It applies the **logistic (sigmoid) function** to the linear combination of input features.
- The output is a probability between 0 and 1.
- We set a threshold (commonly 0.5) to classify:
  - ≥ 0.5 → Class 1
  - < 0.5 → Class 0

### 🔹 Sigmoid Function:

\[
\sigma(z) = \frac{1}{1 + e^{-z}}
\]

---

## 🧠 Learning from Day 4

- Accuracy alone can be misleading for imbalanced datasets.
- **Precision** and **Recall** are essential for evaluating models in domains like healthcare.
- A **Confusion Matrix** helps understand the types of errors your model makes:
  - **True Positives** (TP)
  - **False Positives** (FP)
  - **True Negatives** (TN)
  - **False Negatives** (FN)

---
## 📊 Dataset

- **Breast Cancer Dataset** from `scikit-learn`
- Classes:
  - **0** = Malignant (cancerous)
  - **1** = Benign (non-cancerous)
- 30 numeric features describing tumor characteristics.

---
