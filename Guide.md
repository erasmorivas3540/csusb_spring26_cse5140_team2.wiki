# 🧠 Phase 1: Neural Networks Implementation Plan

---

## 📌 Overview

Phase 1 focuses on building a strong baseline, implementing a neural network model, and conducting structured evaluation and analysis. The goal is to ensure robust data preparation, controlled experimentation, and reproducible results.

---

## 📚 Contents

- [Step 1: Data Preparation & Baseline](#step-1-data-preparation--baseline)
- [Step 2: Neural Network Implementation](#step-2-neural-network-implementation)
- [Step 3: Analysis & Finalization](#step-3-analysis--finalization)

---

# Step 1: Data Preparation & Baseline  
📅 **Deadline: Thursday, Feb 12**

## 1.1 Data Setup

- Load all 1M rows.
- Shuffle using a fixed random seed.
- Set aside **50% of the data as a final holdout set** (never touch until final evaluation).

## 1.2 Development Split

- Use remaining 50% for development.
- Split into:
  - 2/3 Training
  - 1/3 Validation

## 1.3 Feature Engineering

Create structured feature families:

- Temporal features
- Spatial / distance-based features
- Documented proxy variables

Ensure preprocessing pipeline is consistent and reproducible.

## 1.4 Baseline Model

- Implement:
  - Linear Regression
  - Or Ridge / Lasso
- Validate performance on validation set.
- Record baseline metrics for comparison.

---

# Step 2: Neural Network Implementation  
📅 **Deadline: Thursday, Feb 19**

## 2.1 Architecture Design

- Design a PyTorch tabular neural network.
- Include regularization:
  - Dropout
  - Weight decay
- Keep architecture stable and interpretable.

## 2.2 Hyperparameter Tuning

- Run limited tuning budget:
  - 20–50 trials
- Tune on validation set only.
- Prevent leakage into final holdout set.

## 2.3 Model Evaluation

- Select best model using validation performance.
- Evaluate once on the final holdout test set (from the 50% split).
- Report:
  - RMSE
  - MAE
  - R²

---

# Step 3: Analysis & Finalization  
📅 **Deadline: Thursday, Feb 26**

## 3.1 Feature Importance

- Apply:
  - SHAP
  - Or permutation importance
- Group correlated features if necessary.

## 3.2 Hypothesis Testing (H1)

- Compare Neural Network vs Baseline.
- Use:
  - RMSE
  - MAE
  - R²
- Reserve MAPE for final phase.

## 3.3 Notebook Finalization

Ensure:

- `NN_Analysis.ipynb` runs end-to-end.
- Execution works on NRP.
- Results are reproducible.
- Code is clean and documented.

---

# ✅ Success Criteria

- Strict data split integrity.
- Strong baseline comparison.
- Well-regularized neural network.
- Clear evaluation and reproducibility.
