# Loan Approval Model

This project builds a loan approval classifier using Logistic Regression in a Jupyter notebook.

## Project Structure

- `loan.ipynb` - data loading, preprocessing, model training, evaluation, prediction, and plots
- `loan.csv` - dataset used by the notebook
- `requirements.txt` - Python dependencies

## Features Used

- gender
- married
- education
- income
- loan_amount
- credit_score
- employment_years

## Target

- loan_status

## Setup

1. Create and activate a virtual environment.
2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Open `loan.ipynb` in VS Code or Jupyter and run all cells.

## Model

- Algorithm: Logistic Regression
- Split: 80 percent train, 20 percent test
- Metrics: Accuracy, Confusion Matrix, Classification Report

## Notes

- Categorical features are label encoded.
- The notebook also includes basic visualizations for feature importance and class distribution.
