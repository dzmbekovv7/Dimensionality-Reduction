# Dimensionality Reduction — Principal Component Analysis (PCA)

## Overview

This repository documents my learning journey through **Dimensionality Reduction**, with a primary focus on **Principal Component Analysis (PCA)**.

The goal of this project is to develop a strong understanding of PCA, starting with its fundamental concepts and mathematical foundations, progressing toward implementing the algorithm from scratch using NumPy and applying it with Scikit-learn.

The repository combines theoretical knowledge, mathematical exercises, practical implementations, and data visualizations.

## Learning Objectives

By completing this project, I aim to:

- Understand dimensionality reduction and its importance in Machine Learning.
- Explain the Curse of Dimensionality and its implications.
- Understand the mathematical foundations behind PCA.
- Work with variance, covariance, covariance matrices, eigenvectors, and eigenvalues.
- Understand how PCA identifies principal components.
- Interpret explained variance and explained variance ratios.
- Implement PCA from scratch using NumPy.
- Apply PCA using Scikit-learn.
- Visualize high-dimensional data in lower-dimensional spaces.

## Learning Progress

### Phase 1 — Foundations
**Status: Completed**

Topics covered:

- What is Dimensionality?
- Curse of Dimensionality
- Dimensionality Reduction
- Feature Selection vs. Feature Extraction
- PCA Intuition

### Phase 2 — Mathematics Behind PCA
**Status: Completed**

Topics covered:

- Mean and Variance
- Covariance
- Covariance Matrix
- Standardization
- Vectors and Matrices
- Eigenvectors
- Eigenvalues

### Phase 3 — PCA Algorithm
**Status: Completed**

Topics covered:

- Principal Components (PC1, PC2, PC3, ...)
- Finding Principal Components
- Explained Variance
- Explained Variance Ratio
- Choosing the Number of Components
- Dimensionality Transformation
- Information Loss

### Phase 4 — Practical Python
**Status: In Progress**

Planned work:

- Implementing PCA from scratch using NumPy.
- Calculating the covariance matrix.
- Computing eigenvalues and eigenvectors.
- Sorting principal components by explained variance.
- Projecting data onto selected principal components.
- Comparing the implementation with Scikit-learn.

### Phase 5 — Practical Application & Visualization
**Status: Planned**

Planned work:

- Applying PCA to real-world datasets.
- Reducing high-dimensional datasets to 2D and 3D.
- Visualizing principal components.
- Comparing original and transformed datasets.
- Evaluating information loss and explained variance.

## Repository Structure

```text
Dimensionality-Reduction/
│
├── notebooks/
│   ├── 01_pca_from_scratch.ipynb
│   ├── 02_pca_with_sklearn.ipynb
│   └── 03_pca_visualization.ipynb
│
├── src/
│   └── pca.py
│
├── data/
│   ├── raw/
│   └── processed/
│
├── reports/
│
├── README.md
├── requirements.txt
└── .gitignore
```

*The structure represents the intended project organization and will evolve as practical work is added.*

## Technologies

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Learning Approach

The project follows a progressive learning approach:

1. **Theory:** Understand the concepts and mathematical foundations.
2. **Mathematics:** Solve exercises and understand the calculations behind PCA.
3. **Implementation:** Reproduce the PCA algorithm using NumPy.
4. **Application:** Apply PCA to datasets using Scikit-learn.
5. **Evaluation:** Analyze explained variance, information loss, and visualizations.

The theoretical phases are documented through learning notes and mathematical understanding. Practical phases are supported by Python implementations and experiments.

## Current Progress

Currently, Phases 1–3 are completed. I am working on Phase 4, focusing on implementing PCA from scratch using NumPy.

---

*This repository is part of my ongoing Machine Learning learning journey.*