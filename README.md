
# Retention Risk Service

A machine learning project focused on identifying customers at risk of churning using supervised learning.

## Current Milestone: Baseline

Week 03 — Data Contract

### Objective

Establish a reliable dataset, define the churn prediction target, and create reproducible train, validation, and test splits.

### Dataset

IBM Telco Customer Churn dataset.

- Original records: 7,043
- Original features: 21 columns
- Target: `Churn`
- Binary encoding: No = 0, Yes = 1
- Identifier: `customerID`

### Data Contract

- Customer identifiers are excluded from model features.
- Target is separated from input features.
- Historical `TotalCharges` is retained.
- Missing numerical values are preserved for later preprocessing.
- Stratified splitting maintains approximate target proportions.

### Data Splits

| Split      | Percentage |
| ---------- | ---------: |
| Train      |        70% |
| Validation |        15% |
| Test       |        15% |

Random state: 42

### Split Integrity

- No customer ID overlaps across splits.
- Every customer belongs to exactly one split.
- Target balance is checked across all splits.
- Split IDs are saved for reproducibility.

### Project Structure

```text
data/
├── raw/
├── processed/
└── splits/

notebooks/
└── 01_data_contract.ipynb
```

### Upcoming Work

- Probability and statistical analysis
- Logistic regression
- Decision tree baseline
- Model evaluation and threshold selection
- Model reproducibility
