# Energy Consumption Anomaly Detection using Singular Value Decomposition (SVD)

> Final project for the **Applied Linear Algebra** course.

## Overview

This project presents an unsupervised approach for detecting anomalies in hourly energy consumption data using **Singular Value Decomposition (SVD)**. The main idea is to model the normal behavior of the electrical system through a low-rank approximation of the data matrix and identify abnormal observations using the reconstruction error.

Unlike machine learning approaches that require labeled data, this methodology relies entirely on concepts from **Linear Algebra**, demonstrating how matrix factorization techniques can be applied to solve real-world data analysis problems.

---

## Problem Statement

Modern electrical systems continuously generate large volumes of consumption data. Although most observations follow predictable daily patterns, unexpected events such as equipment failures, sensor errors, outages, or unusual demand spikes may occur.

Detecting these anomalies manually is impractical due to the amount of available data. Therefore, this project proposes a mathematical model capable of learning the normal behavior of the system and automatically identifying observations that significantly deviate from it.

---

## Objectives

### General Objective

Model the normal behavior of energy consumption using Singular Value Decomposition (SVD) and detect anomalous observations through reconstruction error analysis.

### Specific Objectives

- Construct a matrix representation of hourly energy consumption.
- Apply Singular Value Decomposition to obtain a low-rank approximation.
- Analyze the singular values to identify the dominant consumption patterns.
- Reconstruct the original data using only the principal components.
- Detect anomalous days based on reconstruction error.

---

## Mathematical Foundation

Given the data matrix

\[
X \in \mathbb{R}^{m \times 24},
\]

where each row represents one day of hourly energy consumption, the Singular Value Decomposition is defined as

\[
X = U\Sigma V^T.
\]

A low-rank approximation is then obtained by retaining only the first \(k\) singular values:

\[
X_k = U_k\Sigma_kV_k^T.
\]

According to the **Eckart–Young–Mirsky Theorem**, this matrix is the best rank-\(k\) approximation of the original matrix in the Frobenius norm.

Finally, the reconstruction error for each day is computed as

\[
e_i=\|x_i-\hat{x}_i\|_2,
\]

where large errors indicate observations that cannot be accurately represented by the learned subspace and are therefore considered anomalies.

---

## Methodology

The proposed workflow consists of the following stages:

1. Load the hourly energy consumption dataset.
2. Convert the time series into a daily consumption matrix.
3. Normalize the data.
4. Compute the Singular Value Decomposition.
5. Select the number of principal components.
6. Reconstruct the data using a low-rank approximation.
7. Compute the reconstruction error.
8. Detect anomalous observations using a statistical threshold.
9. Visualize and analyze the detected anomalies.

---

## Project Structure

```text
.
├── data/
│   └── AEP_hourly.csv
│
├── notebook/
│   └── anomaly_detection.ipynb
│
├── report/
│   └── report.tex
│
├── figures/
│
├── README.md
└── requirements.txt
```

---

## Dataset

The project uses the **Hourly Energy Consumption Dataset**, containing real hourly electricity demand measurements.

Each record contains:

- Date and time
- Energy consumption (MW)

The data are reorganized so that each row corresponds to one day and each column represents one hour.

---

## Technologies

- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-Learn
- Jupyter Notebook
- LaTeX

---

## Linear Algebra Concepts

This project applies several fundamental concepts from Applied Linear Algebra:

- Matrix representation of data
- Vector spaces
- Orthogonal projections
- Matrix rank
- Singular Value Decomposition (SVD)
- Low-rank approximation
- Euclidean norm
- Frobenius norm
- Reconstruction error
- Dimensionality reduction

---

## Results

The SVD successfully models the dominant patterns of daily energy consumption while filtering out local variations and noise.

Days presenting unusually large reconstruction errors are identified as potential anomalies, providing an interpretable and mathematically rigorous method for anomaly detection without requiring labeled data.

---

## Future Work

Possible extensions of this project include:

- Principal Component Analysis (PCA) of reconstruction residuals.
- Clustering of anomalies.
- Seasonal analysis.
- Comparison with supervised anomaly detection algorithms.
- Real-time anomaly detection.

---

## References

- Golub, G. H., & Van Loan, C. F. *Matrix Computations*.
- Trefethen, L. N., & Bau III, D. *Numerical Linear Algebra*.
- Strang, G. *Linear Algebra and Its Applications*.
- Hastie, T., Tibshirani, R., & Friedman, J. *The Elements of Statistical Learning*.

---

## Author

**María**

Applied Linear Algebra Project

Computer Science and Engineering
