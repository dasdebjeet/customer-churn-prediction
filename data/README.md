# Dataset Documentation

## Dataset Source

**Dataset:** IBM Telco Customer Churn <br>
**Source:** [Kaggle – Telco Customer Churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)<br>
**Original filename:** `WA_Fn-UseC_-Telco-Customer-Churn.csv`

## Dataset Overview

The dataset contains customer-level information from a telecommunications company. It includes customer demographics, subscribed services, account information, billing details, and churn status.

| Attribute | Description |
|---|---|
| Records | 7,043 |
| Features | 21 |
| Target variable | `Churn` |
| Data format | CSV |
| Problem type | Binary Classification |

## Dataset Features

The dataset contains the following categories of information:

- **Customer demographics:** Gender, Senior Citizen, Partner, Dependents.
- **Customer account:** Tenure, Contract, Paperless Billing, Payment Method.
- **Telecommunication services:** Phone Service, Multiple Lines, Internet Service.
- **Additional services:** Online Security, Online Backup, Device Protection, Tech Support, Streaming TV, Streaming Movies.
- **Billing information:** Monthly Charges, Total Charges.
- **Target:** Churn.

## Directory Structure

```text
data/
├── raw/
│   └── WA_Fn-UseC_-Telco-Customer-Churn.csv
├── interim/
├── processed/
└── README.md
```

| Directory | Purpose |
|---|---|
| `raw/` | Original, untouched dataset |
| `interim/` | Intermediate data transformations |
| `processed/` | Cleaned and model-ready datasets |

## Data Management Guidelines

1. Preserve the original dataset in `raw/` without modifications.
2. Perform data cleaning and transformations programmatically.
3. Store intermediate datasets in `interim/`.
4. Store final cleaned datasets in `processed/`.
5. Document any additional datasets and their sources.
6. Never overwrite the original dataset during preprocessing.

## Target Variable

**Column:** `Churn`

The target indicates whether a customer discontinued the telecommunications service.

| Value | Meaning |
|---|---|
| Yes | Customer churned |
| No | Customer retained the service |

## Usage Notes

- The original dataset is maintained locally and excluded from Git.
- Obtain the dataset from the source link above.
- Check the dataset's licence and redistribution conditions before redistributing it.
- All preprocessing and feature engineering will be documented in the project's notebooks and source code.

## Project Objective

Use the dataset to investigate customer churn patterns, identify factors associated with customer attrition, and develop a machine learning system to predict customers at risk of churning.