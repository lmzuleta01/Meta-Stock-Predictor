# 📈 META Stock Price Prediction Using Financial Modeling & Machine Learning

## 📊 Overview
This project applies data analysis and machine learning techniques to predict the future quarterly average stock price of Meta Platforms, Inc. (META) based on its historical financial performance and market data. Using a combination of balance sheet, income statement, and cash flow data, the model learns patterns between Meta's financial health and its stock performance over time.

The notebook integrates real-world financial data fetched directly from Yahoo Finance via the yfinance API, processes it into engineered time-series features, and builds a predictive model using Random Forest Regression. The project demonstrates the practical use of AI modeling, feature engineering, and predictive analytics in a financial forecasting context.

## 🔑 Key Features

### 📥 Data Collection
- Automatically retrieves Meta's quarterly financial statements (income, balance sheet, and cash flow) and 8 years of daily adjusted close prices using yfinance.

### 🛠️ Data Processing & Feature Engineering
- Merges multiple financial statements into a unified quarterly dataset.
- Calculates rolling averages, standard deviations, and slope trends over 4 previous quarters.
- Generates predictive features representing the company's financial and market health.

### 🤖 Modeling Approach
- Uses a Random Forest Regressor to predict the next quarter's average stock price.
- Incorporates a time-series aware train/test split to prevent data leakage.
- Evaluates model performance using MAE, RMSE, and MAPE metrics.

### 📊 Visualization
- Plots Actual vs Predicted quarterly average prices for visual model validation.
- Provides insight into how financial fundamentals correlate with future price movement.

## 🛠️ Tools & Libraries
- **Languages & Frameworks**: Python, Jupyter Notebook (.ipynb)
- **Libraries**: yfinance, pandas, numpy, matplotlib, scikit-learn, sqlite3
- **Machine Learning Model**: Random Forest Regressor (scikit-learn)

## 📈 Results
The model successfully constructs a predictive dataset using Meta's recent quarterly data and generates forecasts for upcoming quarters. The output visualization compares actual vs predicted stock prices, highlighting both the potential and limitations of financial-based predictive modeling with limited historical data.

## 🚀 Future Improvements
- Extend dataset with more historical quarters for stronger model learning.
- Add macroeconomic indicators (e.g., NASDAQ index, interest rates, inflation).
- Experiment with Gradient Boosting, XGBoost, or LSTM for better time-series forecasting.
- Implement log-scaled targets to improve proportional prediction accuracy.
