# Logistic Regression (Breast Cancer Diagnosis)

This project is a simple end-to-end **Logistic Regression** classification workflow using the **Breast Cancer Wisconsin** dataset (stored as `data.csv`).

## What this project does

- Loads the dataset from `data.csv`
- Checks for missing values
- Encodes the target column `diagnosis`:
  - `M` (Malignant) → `1`
  - `B` (Benign) → `0`
- Scales all feature columns using `StandardScaler`
- Splits data into train/test sets
- Trains a `LogisticRegression` classifier
- Evaluates the model using:
  - Accuracy
  - Classification report (precision, recall, f1-score)

## Files

- `app.ipynb` — notebook containing all steps (data prep → training → evaluation)
- `data.csv` — dataset used by the notebook

## How to run

1. Open `app.ipynb` in VS Code (or Jupyter).
2. Run cells from top to bottom.

## Requirements

This notebook uses:
- pandas
- seaborn
- scikit-learn

Install with:

```bash
pip install pandas seaborn scikit-learn
```

## Output

At the end of the notebook you will see:

- Model accuracy (as a percentage)
- A full classification report for both classes (benign vs malignant)
