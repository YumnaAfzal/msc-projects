# Predicting Alcohol Intake from Liver Enzyme Biomarkers

Can routine blood test results estimate how much a person drinks? This project compares five regression models in Python.

## Data
[UCI Liver Disorders](https://archive.ics.uci.edu/dataset/60/liver+disorders): 345 male individuals.
Features: MCV, ALP, SGPT, SGOT, GGT. Target: drinks per day (half-pint equivalents).

## Methods
- Exploratory analysis, skew transformations, IQR outlier removal, standardisation
- Linear, Ridge, SVR, Random Forest and XGBoost regression
- 80/20 train/test split, 5-fold cross-validation, GridSearchCV tuning

## Results
Ridge regression performed best in cross-validation (RMSE 2.72, R² 0.10).

| Test set metric | Ridge regression |
|---|---|
| RMSE | 2.95 |
| MAE | 2.37 |
| R² | 0.18 |

GGT was the most important predictor in the Random Forest analysis.

![Actual vs predicted drinks per day from Ridge regression](actual-vs-predicted.png)

Predictions cluster at the lower end, so heavier drinkers are underestimated.

## Limitations
The biomarkers explain only a small part of the variation in drinking, and the model underestimates heavier drinkers. The data is small and male-only, with no age or BMI. It is not suitable for clinical use.

## Tools
Python, pandas, NumPy, scikit-learn, XGBoost, Google Colab

## Team and my contribution
This was a group project. I was involved in all stages, including data preprocessing and exploratory analysis, feature engineering, model development and the discussion.

