# EESA-PS01-Load-Forecasting# Day-Ahead Electricity Load Forecasting — EESA PS01

## Objective
Predict the next 24 hourly electricity loads using the preceding 168 hours of historical data.

## Methodology
- Exploratory data analysis and preprocessing
- Feature engineering
- Leakage-free validation
- Histogram Gradient Boosting Regressor
- MAE, RMSE and detailed error analysis

## How to Run
1. Open the `.ipynb` notebook in Google Colab.
2. Upload the provided `training.csv` and `validation.csv` datasets.
3. Run all cells sequentially.
4. View the generated predictions, evaluation metrics and error analysis graphs.

## Initial Results
- Validation MAE: 1,272.07 MW
- Validation RMSE: 1,852.86 MW
- MAE reduction over yesterday baseline: 43.5%

## Remaining Work
Model comparison, hyperparameter tuning, feature optimization and final test predictions.
