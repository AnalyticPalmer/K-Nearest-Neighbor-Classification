# Dataset Description

## Breast Cancer Wisconsin Diagnostic Dataset

### Overview

The Breast Cancer Wisconsin Diagnostic Dataset is a widely used machine learning dataset for binary classification tasks. The dataset contains features computed from digitized images of fine needle aspirate (FNA) samples of breast masses. The objective is to classify tumors as either malignant (cancerous) or benign (non-cancerous).

This dataset is commonly used to evaluate classification algorithms because it contains real-world medical data with clearly defined target classes.

---

## Dataset Source

The dataset is provided through the Scikit-learn library and originates from the University of Wisconsin Hospitals Breast Cancer Database.

Dataset Loader:

```python
from sklearn.datasets import load_breast_cancer
```

---

## Dataset Characteristics

| Attribute         | Value     |
| ----------------- | --------- |
| Total Samples     | 569       |
| Total Features    | 30        |
| Target Variable   | Diagnosis |
| Number of Classes | 2         |
| Missing Values    | None      |
| Data Type         | Numerical |

---

## Target Classes

| Class | Description |
| ----- | ----------- |
| 0     | Malignant   |
| 1     | Benign      |

The target variable represents whether a tumor is cancerous or non-cancerous.

---

## Feature Categories

The dataset contains 30 numerical features derived from cell nuclei measurements.

### Mean Features

* Mean Radius
* Mean Texture
* Mean Perimeter
* Mean Area
* Mean Smoothness
* Mean Compactness
* Mean Concavity
* Mean Concave Points
* Mean Symmetry
* Mean Fractal Dimension

### Standard Error Features

* Radius Error
* Texture Error
* Perimeter Error
* Area Error
* Smoothness Error
* Compactness Error
* Concavity Error
* Concave Points Error
* Symmetry Error
* Fractal Dimension Error

### Worst Features

* Worst Radius
* Worst Texture
* Worst Perimeter
* Worst Area
* Worst Smoothness
* Worst Compactness
* Worst Concavity
* Worst Concave Points
* Worst Symmetry
* Worst Fractal Dimension

---

## Data Quality Assessment

A preliminary data quality check was performed before model development.

### Missing Values

The dataset contains no missing values.

```python
df.isnull().sum()
```

Result:

```text
All features contain 0 missing values.
```

### Duplicate Records

Duplicate records can be checked using:

```python
df.duplicated().sum()
```

No significant duplicate records were found during analysis.

---

## Data Preprocessing

Before training the K-Nearest Neighbor model, the following preprocessing steps were applied:

### Feature and Target Separation

The target variable was separated from the predictor variables.

```python
X = df.drop('target', axis=1)
y = df['target']
```

### Train-Test Split

The dataset was divided into:

* Training Set: 80%
* Testing Set: 20%

```python
train_test_split(
    X,
    y,
    test_size=0.2,
    random_state=42,
    stratify=y
)
```

### Feature Scaling

Since KNN relies on distance calculations, feature scaling was applied using StandardScaler.

```python
from sklearn.preprocessing import StandardScaler

scaler = StandardScaler()
```

Scaling ensures that all features contribute equally to distance calculations.

---

## Why This Dataset Was Chosen

The Breast Cancer Wisconsin Dataset was selected because:

* It is a well-known benchmark dataset for classification tasks.
* It contains high-quality numerical features suitable for KNN.
* It has no missing values, reducing preprocessing complexity.
* It represents a real-world healthcare application.
* It allows evaluation using multiple classification metrics.

---

## Expected Machine Learning Task

### Problem Type

Binary Classification

### Objective

Predict whether a tumor is:

* Malignant (0)
* Benign (1)

based on the diagnostic measurements provided in the dataset.

### Evaluation Metrics

The KNN classifier was evaluated using:

* Accuracy
* Precision
* Recall
* F1-Score
* Confusion Matrix
* Classification Report

These metrics provide a comprehensive assessment of model performance beyond simple accuracy.

---

## Summary

The Breast Cancer Wisconsin Diagnostic Dataset is a clean, structured, and highly suitable dataset for classification problems. Its numerical features, absence of missing values, and real-world medical relevance make it an excellent choice for demonstrating the implementation and evaluation of a K-Nearest Neighbor classification model.
