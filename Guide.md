# 🧠 Phase 1: Neural Networks Implementation Guide

---

## 📌 Overview

Phase 1 focuses on building a rigorous modeling pipeline using both classical statistical models and neural networks.  

The purpose of this phase is to:

- Establish clean and reproducible data splits  
- Build a strong baseline model  
- Implement a regularized neural network  
- Evaluate models fairly and without leakage  
- Interpret and compare results  

This document explains both **what to do** and **why it matters**.

---

# 📚 Key Concepts

Before starting, it is important to understand the following terms.

## 🔹 Empirical Risk
The average prediction error of a model on a dataset.  
Training minimizes empirical risk on the training data.

## 🔹 Data Leakage
When information from validation or test sets accidentally influences model training.  
This leads to overly optimistic results.

## 🔹 Baseline Model
A simple reference model used for comparison.  
It establishes a performance floor and helps determine whether a complex model truly adds value.

## 🔹 Feature Engineering
The process of transforming raw data into meaningful input variables (features) that improve model performance.

## 🔹 Regularization
Techniques that prevent overfitting by controlling model complexity.

## 🔹 Overfitting
When a model performs well on training data but poorly on unseen data.

## 🔹 Holdout Set
A portion of data that is completely untouched during model development and used only for final evaluation.

---

# Step 1: Data Preparation & Baseline  
📅 Deadline: Thursday, Feb 12

---

## 1.1 Data Setup

### What to Do

- Load all 1,000,000 rows.
- Shuffle using a fixed random seed.
- Split:
  - 50% → Final Holdout Set (never use until final evaluation)
  - 50% → Development Data

### Why This Matters

A holdout set simulates real-world deployment.  
If you tune your model using it, evaluation becomes biased.

Using a fixed random seed ensures:
- Reproducibility
- Consistent experimental comparison

---

## 1.2 Development Split

From the 50% development portion:

- 2/3 → Training Set
- 1/3 → Validation Set

### Purpose

- Training Set: Learn model parameters  
- Validation Set: Select hyperparameters  
- Holdout Set: Final unbiased evaluation  

This three-way split prevents overfitting to validation or test data.

---

## 1.3 Feature Engineering

### Definition

Feature engineering transforms raw variables into structured inputs that better represent underlying patterns.

### Feature Families

#### Temporal Features
Time-based signals such as:
- Hour
- Day of week
- Month
- Seasonal patterns

These capture cyclical behavior.

#### Spatial / Distance Features
Features related to:
- Geographic position
- Distance to key points
- Local density metrics

These capture location-based effects.

#### Proxy Variables
Engineered variables that approximate hidden mechanisms using observable data.

### Best Practices

- Avoid target leakage.
- Document transformations.
- Standardize inputs if necessary.
- Keep pipeline reproducible.

---

## 1.4 Baseline Model

### What is a Baseline?

A simple model used as a performance benchmark.

### Models to Implement

- Linear Regression  
- Ridge Regression (adds L2 penalty)
- Lasso Regression (adds L1 penalty)

### Why Baselines Matter

If your neural network does not outperform the baseline,  
it may not justify added complexity.

### Metrics to Record

- RMSE (Root Mean Squared Error)
- MAE (Mean Absolute Error)
- R² (Coefficient of Determination)

---

# Step 2: Neural Network Implementation  
📅 Deadline: Thursday, Feb 19

---

## 2.1 Architecture Design

### What is a Neural Network?

A function approximator composed of layers of weighted connections and nonlinear activations.

### Tabular Neural Network

For structured data:
- Fully connected layers
- Nonlinear activation functions
- Regularization components

### Regularization Methods

#### Dropout
Randomly disables neurons during training to prevent co-adaptation.

#### Weight Decay
Penalizes large weights to reduce model complexity.

---

## 2.2 Hyperparameter Tuning

### What are Hyperparameters?

Settings that control training but are not learned directly:
- Learning rate
- Batch size
- Number of layers
- Dropout rate

### Tuning Rules

- 20–50 trials maximum
- Tune only on validation set
- Never use holdout set for tuning

---

## 2.3 Model Evaluation

After selecting the best validation model:

- Evaluate once on final holdout set.
- Report:
  - RMSE
  - MAE
  - R²

### Why Only Once?

Repeated evaluation on the holdout set effectively turns it into a validation set and causes leakage.

---

# Step 3: Analysis & Finalization  
📅 Deadline: Thursday, Feb 26

---

## 3.1 Feature Importance

### Definition

A method for measuring how much each feature influences predictions.

### Methods

- SHAP (model-based explanation)
- Permutation Importance (measures performance drop when feature is shuffled)

Group correlated features if needed.

---

## 3.2 Hypothesis Testing (H1)

Primary hypothesis:

> The neural network outperforms the baseline model.

Compare using:
- RMSE
- MAE
- R²

Reserve MAPE for later phases.

---

## 3.3 Notebook Finalization

Ensure:

- `NN_Analysis.ipynb` runs end-to-end
- Fixed random seeds
- Clean modular code
- No hard-coded paths
- Works on NRP environment
- Clear markdown explanations

---

# ✅ Success Criteria

Phase 1 is complete when:

- Data splits are clean and reproducible
- Baseline model is validated
- Neural network is tuned without leakage
- Final holdout evaluation is unbiased
- Feature importance is clearly interpreted
- Notebook runs cleanly and reproducibly

---

# 🎯 Final Goal

By the end of Phase 1, you should have:

- A fair comparison between simple and complex models
- A robust neural network implementation
- A clean experimental framework ready for extension
