# Titanic Survival Prediction — Decision Tree from Scratch

A hands-on Machine Learning project that builds a Decision Tree classifier from scratch using Python and NumPy, based on the Titanic passenger dataset.

## Overview

This project explores how Decision Tree algorithms work internally by implementing the main concepts without using ready-made Machine Learning libraries.

Instead of relying on `scikit-learn`, the decision tree is built step by step using NumPy, Python's standard library, and Matplotlib for visualization.

The goal is to understand how a decision tree evaluates features, selects splits, makes predictions, and controls overfitting.

## Dataset

The project uses the Titanic passenger dataset.

- Original dataset: 891 passenger records
- Records retained after handling missing values: 712
- Target variable: `Survived`

### Features Used

| Feature    | Type       |
| ---------- | ---------- |
| `pclass`   | Discrete   |
| `gender`   | Discrete   |
| `age`      | Continuous |
| `fare`     | Continuous |
| `embarked` | Discrete   |

The target variable indicates whether a passenger survived:

- `0` — Did not survive
- `1` — Survived

## Key Concepts Implemented

This notebook covers the following Machine Learning concepts:

- **Impurity Measures**

  - Misclassification Error
  - Gini Impurity
  - Entropy

- **Feature Selection**

  - Information Gain
  - Best Threshold Selection
  - Discrete Feature Splitting

- **Decision Tree Construction**

  - Recursive Tree Building
  - Leaf Nodes and Majority Voting
  - Prediction for New Samples

- **Overfitting Control**

  - Maximum Tree Depth
  - Minimum Samples Split
  - Minimum Samples Leaf
  - Minimum Impurity Decrease
  - Cost-Complexity Pruning (Weakest-Link Pruning)

## Technologies Used

- Python
- NumPy
- Matplotlib
- Jupyter Notebook
- Python Standard Library (`csv`, `os`, `io`, `copy`)

**Note:** The decision tree is implemented manually. No ready-made model from Scikit-learn or other Machine Learning libraries is used.

## Project Structure

```text
MyJupyterProject/
│
├── Machine Learning With Titanic.ipynb
├── assets/
│   └── titanic.csv
│
└── README.md
```

The `assets/titanic.csv` file is the local dataset location expected by the notebook. If it is not available, the notebook attempts to download the dataset from its public source.

## Installation & Usage

### 1. Clone the Repository

```bash
https://github.com/amir127591/-Python-Projects.git
```

### 2. Install Dependencies

```bash
pip install numpy matplotlib notebook
```

### 3. Start Jupyter Notebook

```bash
jupyter notebook
```

### 4. Open the Notebook

Open `Machine Learning With Titanic.ipynb` and run the cells in order.

**Dataset source:**
[ Titanic Dataset — DataScienceDojo ](https://raw.githubusercontent.com/datasciencedojo/datasets/master/titanic.csv)

## Results & Experiments

The notebook includes experiments with:

- A depth-limited decision tree.
- An unrestricted tree to demonstrate overfitting.
- Different stopping parameters.
- Cost-complexity pruning using a validation set.

In one experiment, the pruned tree achieved approximately **82.6% test accuracy**.

The results demonstrate how controlling tree complexity can improve generalization to unseen data.

## Learning Objectives

Through this project, I practiced:

- Understanding the mathematics behind Decision Trees.
- Implementing Machine Learning algorithms from scratch.
- Working with real-world datasets.
- Evaluating model performance.
- Understanding overfitting and pruning.
- Using Python and NumPy for Machine Learning experiments.

## Amirmohammad Mahdavi

Machine Learning | Python | Artificial Intelligence

---

*This project is part of my journey in learning Artificial Intelligence and Machine Learning through practical implementation.*
