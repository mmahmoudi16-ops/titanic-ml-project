# Titanic Survival Prediction

# Titanic Survival Prediction

Supervised learning project for the Kaggle competition [Titanic - Machine Learning from Disaster](https://www.kaggle.com/competitions/titanic).

**Kaggle Notebook:** https://www.kaggle.com/code/maryammahmoudi16/titanic-survival-prediction-supervised-learning

## Project Overview
Binary classification: predict whether a passenger survived based on features such as sex, age, ticket class, and fare.

## Workflow
- Exploratory Data Analysis (EDA)
- Data preparation: missing values, feature engineering (Title, FamilySize, IsAlone, HasCabin), encoding, scaling
- Models: Logistic Regression, KNN, Decision Tree, Random Forest
- Evaluation: accuracy, precision, recall, F1-score, confusion matrix, 5-fold cross-validation

## Results
| Model | 5-Fold CV Accuracy |
|---|---|
| Logistic Regression | 0.827 |
| Random Forest | 0.822 |
| Decision Tree | 0.805 |
| KNN | 0.801 |

**Final model:** Logistic Regression
**Kaggle Public Score:** 0.77033

## Files
- `titanic_survival_prediction.ipynb` — full notebook
- `submission.csv` — Kaggle submission file

## Author
Maryam Mahmoudi
