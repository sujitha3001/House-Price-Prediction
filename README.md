# House Price Prediction Using Machine Learning

## Project Overview
This project predicts house prices using Machine Learning algorithms in Python. The project uses housing data to train and evaluate different regression models.

## Objectives
- Explore and preprocess housing datasets.
- Handle missing values.
- Perform feature engineering.
- Train and evaluate regression models.
- Predict house prices using the best-performing model.

## Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- XGBoost
- Google Colab

## Machine Learning Algorithms
1. Lasso Regression
2. Ridge Regression
3. XGBoost Regressor

## Model Performance

| Model | RMSE | MAE | R² Score |
|---|---:|---:|---:|
| Lasso | 32609.26 | 19881.36 | 0.8614 |
| Ridge | 41272.76 | 20882.53 | 0.7779 |
| XGBoost | 25809.02 | 15936.80 | 0.9132 |

XGBoost achieved the best validation performance among the three models.

## Project Files
- `House_Price_Predictions.ipynb` – Complete project notebook.
- `House_Price_Prediction_Project_Report Sujii.pdf` – Project documentation.
- `House_Price_Predictions.csv` – Final prediction output.

## Dataset
Kaggle – House Prices: Advanced Regression Techniques.

https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques/data

## Conclusion
This project demonstrates how Machine Learning regression algorithms can be used to predict house prices. XGBoost achieved the best results on the validation dataset.
