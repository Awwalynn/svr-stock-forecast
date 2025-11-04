# 📈 Stock Price Forecasting using SVR (GGRM & ICBP)

This project focuses on forecasting the future prices of **GGRM** and **ICBP** stocks using **Support Vector Regression (SVR)**.  
It aims to compare the model performance **with and without Feature Engineering**, using only **historical OHLCV data** (Open, High, Low, Close, and Volume).

---

## 🧠 Objectives
- Build an SVR model to predict **Price_Change**.
- Apply **Feature Engineering** techniques to improve prediction accuracy.
- Compare model results with and without additional engineered features.

---

## ⚙️ Features Used
**Feature Engineering Inputs:**
- `Lag_1_Price` — previous day’s closing price  
- `SMA_7` — 7-day Simple Moving Average  
- `SMA_21` — 21-day Simple Moving Average  
- `RSI` — Relative Strength Index  
- `Volatility_7` — 7-day rolling volatility  
- `Volume_Change` — daily volume percentage change  

**Target Variable:**
- `Price_Change` — percentage change in closing price  

---

## 📊 Dataset
The dataset consists of **historical stock data** for:
- 🏭 **GGRM (PT Gudang Garam Tbk)**
- 🍜 **ICBP (PT Indofood CBP Sukses Makmur Tbk)**  

Data includes:
- Open, High, Low, Close, Volume

---

## 🧩 Model Overview
- Algorithm: **Support Vector Regression (SVR)**
- Kernel : `rbf, linear & polynomial`
- Kernel Parameter :
        kernel: [rbf, linear],
        C: [0.1, 1, 10, 100, 1000],
        gamma: [0.0001, 0.001, 0.01, 0.1, 1, scale],
        epsilon: [0.0001, 0.001, 0.01, 0.1]
        kernel: [poly],
        C: [0.1, 1, 10, 100, 1000],
        gamma: [0.0001, 0.001, 0.01, 0.1, 1, scale],
        degree: [2, 3, 4]
- Hyperparameter tuning: **GridSearchCV**
- Data Split: **80/20**
- Evaluation Metrics: **MAE**, **RMSE**, **R² Score**, **MAPE**

---

## 📈 Results
- Comparison between **base SVR model** and **feature-engineered SVR model**.
- Visualized predictions for future stock trends (up to 30 days ahead).

---

## 💻 Tech Stack
- Python
- NumPy, Pandas, Scikit-learn
- Matplotlib, Seaborn
- Jupyter Notebook / Streamlit

---
