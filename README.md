# Customer Churn Prediction System

An end-to-end Data Science and Machine Learning project focused on identifying customers at risk of churning in the telecommunications industry.

## Overview

Customer churn is a significant business challenge for subscription-based businesses. Losing existing customers directly impacts recurring revenue and increases customer acquisition costs.<br>
This project aims to develop a machine learning system that identifies customers with a high likelihood of discontinuing their services.<br>
Beyond model development, the project explores the complete Data Science lifecycle, from data exploration and feature engineering to model evaluation, explainability, and deployment.

## Business Objectives

- Identify key factors associated with customer churn.
- Understand customer behavior and retention patterns.
- Develop predictive models to estimate customer churn probability.
- Interpret model predictions to support business decisions.
- Build a reproducible and deployable prediction pipeline.

## Dataset

**IBM Telco Customer Churn**

- Records: 7,043 customers
- Features: 21 columns
- Target: `Churn`
- Problem type: Binary Classification

**Source:** [Kaggle – Telco Customer Churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)

For dataset details, acquisition instructions, and data management guidelines, see [`data/README.md`](data/README.md).

## Technology Stack

| Category | Technologies |
|---|---|
| Programming | Python |
| Data Analysis | NumPy, Pandas |
| Visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn |
| Gradient Boosting | XGBoost / LightGBM |
| Explainability | SHAP |
| Experiment Tracking | MLflow |
| Database | SQL |
| API Development | FastAPI |
| Containerization | Docker |
| Testing | Pytest |

## Project Structure

```text
customer-churn-prediction/
├── data/
│   ├── raw/
│   ├── interim/
│   ├── processed/
│   └── README.md
├── notebooks/
├── src/
├── sql/
├── tests/
├── configs/
├── artifacts/
├── reports/
├── docs/
├── requirements.txt
├── pyproject.toml
└── README.md
```

*The directory structure will evolve as development progresses.*

## Project Roadmap

- [ ] Data exploration and quality assessment
- [ ] Data cleaning and preprocessing
- [ ] Exploratory Data Analysis
- [ ] Feature engineering
- [ ] SQL-based business analysis
- [ ] Baseline model development
- [ ] Model optimization and evaluation
- [ ] Model explainability using SHAP
- [ ] Experiment tracking with MLflow
- [ ] Prediction API using FastAPI
- [ ] Dockerization and automated testing
- [ ] CI/CD and deployment

## Installation

### Prerequisites

- Python 3.12+
- [uv](https://docs.astral.sh/uv/)

### Setup

Clone the repository:

```bash
git clone https://github.com/dasdebjeet/customer-churn-prediction.git

cd customer-churn-prediction
```

Create and activate the virtual environment:

```bash
uv venv
source .venv/bin/activate
```

Install dependencies:

```bash
uv pip install -r requirements.txt
```

Obtain the dataset using the instructions in [`data/README.md`](data/README.md).

## Project Status

**Currently:** Week 1 – Data Science Foundations and Exploratory Data Analysis.

This project is actively under development.

## License

To be determined.