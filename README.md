# Forecasting BBRI Stock Closing Prices
### Comparative Analysis of Prophet and ARIMA Models

## Business Understanding

### Background Context
**Bank Rakyat Indonesia (BBRI)** is a state-owned financial institution that holds a strategic position in Indonesia’s financial system.  
With its strong focus on **microcredit services**, BBRI has become one of the primary drivers of national economic growth.  

As one of the most **liquid and actively traded stocks** on the Indonesia Stock Exchange (IDX), BBRI attracts investors seeking both stability and growth potential.  
To support **data-driven investment decisions**, a reliable and accurate **forecasting model** for the stock’s **closing price** is required—one that can capture market dynamics effectively.

---

## Problem Statement
How can we develop a **time series forecasting model** capable of accurately predicting **BBRI’s closing stock price** for the year **2023**, based on **historical data from 2020–2022**?

---

## Goals
- Build a **forecasting model** for BBRI’s stock closing price.  
- Provide **accurate predictions** to support informed investment decisions.  
- Compare the performance of **Prophet** and **ARIMA-based models** to identify which performs best for this financial time series.

---

## Analytical Approach

The analysis was conducted through the following steps:

1. **Data Collection**  
   - Historical BBRI stock closing prices (2020–2023) were obtained from **Yahoo Finance** using the `yfinance` Python module.

2. **Data Preparation**  
   - Cleaned and formatted time series data for modeling.  
   - Split into **in-sample (training)** and **out-sample (testing)** datasets.

3. **Model Implementation**  
   - **ARIMA Model:** Implemented based on theoretical ACF and PACF analysis.  
   - **Auto ARIMA:** Automatically optimized parameters using statistical metrics (AIC/BIC).  
   - **Prophet Model:** Built using Facebook Prophet, including **hyperparameter tuning** for seasonality and changepoint flexibility.

4. **Model Evaluation**  
   - Compared model performance on out-sample data using metrics:  
     - **MSE (Mean Squared Error)**  
     - **RMSE (Root Mean Squared Error)**  
     - **MAPE (Mean Absolute Percentage Error)**  

5. **Result Interpretation**  
   - Analyzed which model offers the best balance between accuracy and interpretability for stock price forecasting.

---

## 🛠️ Tools & Technologies
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557c?style=for-the-badge&logo=plotly&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-76B900?style=for-the-badge&logo=python&logoColor=white)
![Statsmodels](https://img.shields.io/badge/Statsmodels-2C2D72?style=for-the-badge&logo=python&logoColor=white)
![Prophet](https://img.shields.io/badge/Prophet-008080?style=for-the-badge&logo=meta&logoColor=white)
![Google Colab](https://img.shields.io/badge/Google%20Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white)
![Yahoo Finance](https://img.shields.io/badge/Yahoo%20Finance-6001D2?style=for-the-badge&logo=yahoo&logoColor=white)

---

## 📂 Dataset
The dataset was obtained directly from **Yahoo Finance** via the `yfinance` Python library:
```python
import yfinance as yf
data = yf.download("BBRI.JK", start="2020-07-01", end="2023-10-31")
