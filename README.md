# MAGIC Gamma Telescope Classification

[MAGIC.ipynb](MAGIC.ipynb) compares five models for distinguishing gamma-ray events from hadronic background using the [UCI MAGIC dataset](https://archive.ics.uci.edu/dataset/159/magic+gamma+telescope).

## Algorithms implemented

- **K-Nearest Neighbours (KNN)** — uses the majority vote of the 5 closest examples.
- **Gaussian Naive Bayes** — estimates class probabilities using Gaussian distributions.
- **Logistic Regression** — estimates the probability of a gamma-ray event.
- **Support Vector Machine (SVM)** — uses an RBF kernel to learn a nonlinear decision boundary.
- **Neural Network** — uses two hidden layers and tests different layer sizes, dropout rates, learning rates and batch sizes.

## Workflow

- Split the data into 60% training, 20% validation and 20% testing.
- Standardise features and balance the training classes with random oversampling.
- Compare test accuracy, precision, recall and F1-score.
