# House Price Prediction - Advanced Regression 🏡

An end-to-end machine learning pipeline built to predict housing prices using the Ames Housing dataset from Kaggle. 

## Project Overview
This project demonstrates advanced data preprocessing, custom feature engineering, and the implementation of a gradient boosting regression model to accurately predict continuous target variables.

## Technical Stack
* **Language:** Python
* **Libraries:** Pandas, NumPy, Scikit-Learn, XGBoost
* **Environment:** Google Colab

## Key Steps & Methodology
1. **Data Cleaning:** Handled missing categorical data with mode imputation and missing numerical data (like Lot Frontage) using statistical neighborhood medians.
2. **Feature Engineering:** Created high-value composite features, including `TotalSF` (Total Square Footage), `TotalBathrooms`, and `HouseAge` at the time of sale.
3. **Data Transformation:** Applied One-Hot Encoding to translate complex categorical text data into a machine-readable format.
4. **Model Training:** Deployed an `XGBRegressor` (Extreme Gradient Boosting) configured with 500 decision trees to capture complex, non-linear relationships in the housing data.

## Results
Successfully generated price predictions and submitted the resulting file to the Kaggle "House Prices - Advanced Regression Techniques" competition.
