# Telco Customer Churn Prediction

Predicting whether a telecom customer will leave the company (binary classification).

## Dataset
Telco Customer Churn: 7,043 customers, 21 columns (`Telco-Customer-Churn.csv`).

## Workflow
Data understanding, EDA, preprocessing (encoding and scaling), model training and evaluation.

## Results (test set)
| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---|---|---|---|---|
| Logistic Regression | 80.38% | 64.94% | 56.95% | 60.68% | 0.836 |
| KNN (k=40) | 79.10% | 61.11% | 58.82% | 59.95% | 0.829 |
| Decision Tree | 73.06% | 49.59% | 81.02% | 61.52% | 0.828 |
| Random Forest | 76.40% | 54.07% | 74.60% | 62.70% | 0.833 |

Random Forest has the highest F1-score. Its results may vary slightly between library versions.

## How to run
```bash
pip install -r requirements.txt
jupyter notebook Telco_churn_kaggle.ipynb
```
