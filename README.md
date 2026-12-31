
# Retention Risk Service

A telecom retention team can contact only one in five customers. The objective is to estimate churn risk and prioritize a limited outreach list.

## Dataset and prediction target

Use a public telecom churn dataset with one row per customer. The target is the recorded churn outcome. Retain customer IDs for split checks and exclude identifiers and information available only after cancellation from model inputs.

## Data preparation

Start with `notebooks/01_data_contract.ipynb`. Save stratified train, validation and test IDs under `data/splits/`. Check class proportions and verify that no customer appears in two splits. Keep raw data and split IDs out of Git.
