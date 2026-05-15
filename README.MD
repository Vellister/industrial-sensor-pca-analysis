# Industrial Sensor Data Analysis Using PCA

## Multivariate Data Analysis for Predictive Modeling

This repository contains a personal study notebook focused on the application of Principal Component Analysis (PCA) for dimensionality reduction in industrial machine sensor datasets.

The project was developed as part of my studies in Data Science and Machine Learning, with the objective of understanding how multivariate statistical analysis can support predictive modeling workflows in industrial environments.

---

# Business Problem

Modern industrial machines generate large volumes of sensor data continuously.  
These datasets often contain:

- High dimensionality
- Correlated variables
- Redundant information
- Increased computational complexity
- Noise that can negatively impact predictive models

In real-world industrial systems, this creates challenges for:

- Predictive maintenance
- Failure detection
- Operational monitoring
- Machine learning scalability
- Model interpretability

To address this problem, dimensionality reduction techniques such as PCA can be used to transform high-dimensional sensor data into a smaller and more informative feature space while preserving most of the variance present in the original dataset.

---

# Project Objectives

The main goals of this notebook are:

- Understand the mathematical foundations of PCA
- Apply dimensionality reduction techniques to industrial sensor data
- Analyze covariance structures and explained variance
- Improve feature interpretability
- Evaluate predictive modeling performance
- Practice validation strategies used in machine learning pipelines

---

# Techniques Used

- Principal Component Analysis (PCA)
- Multivariate Data Analysis
- Feature Standardization
- Covariance Matrix Analysis
- Explained Variance Analysis
- Cross Validation
- Leave-One-Out Cross-Validation (LOOCV)
- Linear Regression

---

# Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

---

# Workflow

The notebook follows a complete analytical pipeline:

1. Data generation and preprocessing
2. Feature scaling using StandardScaler
3. Covariance matrix analysis
4. Principal Component Analysis (PCA)
5. Explained variance interpretation
6. Dimensionality reduction
7. Predictive model creation
8. Cross-validation evaluation
9. LOOCV validation
10. Final inference testing

---

# Key Learning Points

During the development of this study notebook, the following concepts were explored:

- How PCA identifies directions of maximum variance
- The relationship between covariance and dimensionality reduction
- The importance of feature scaling before PCA
- How dimensionality reduction can reduce redundancy
- Validation strategies for predictive models
- Industrial applications of multivariate analysis

---

# Results

The project demonstrates how PCA can:

- Reduce feature complexity
- Preserve relevant information
- Improve data interpretability
- Support machine learning workflows
- Reduce multicollinearity between variables

The notebook also includes validation procedures to evaluate model robustness after dimensionality reduction.

---

Note on the data
The dataset used in this notebook is entirely synthetic, generated with numpy.random to simulate sensor readings from industrial machines. 
Because the features and target variable are randomly generated, the model's predictive accuracy is expected to be around 50% — this is intentional and does not reflect a flaw in the pipeline. 
The focus of this notebook is the methodology and validation strategy, not the predictive result itself.
