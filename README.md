# Crypto Price Prediction using LSTM

This project predicts Bitcoin (BTC) closing prices using a Long Short-Term Memory (LSTM) neural network trained on historical cryptocurrency price data.

---

## Overview
Cryptocurrency prices follow time-dependent patterns and are highly volatile. This project applies an LSTM-based deep learning model to learn trends from past Bitcoin prices and generate future price predictions using time-series analysis.

---

## Tech Stack
- Python  
- LSTM (Keras / TensorFlow)  
- Pandas, NumPy  
- Matplotlib  
- Scikit-learn  

---

## Key Features
- Historical BTC price data preprocessing  
- MinMax scaling for normalization  
- 60-day sliding window sequence generation  
- LSTM-based time-series forecasting  
- Model evaluation using RMSE  
- Visualization of actual vs predicted prices  

---

## Dataset
- Bitcoin historical price data (BTC-USD)
- Daily closing prices

---

## Results
The model captures the overall trend of Bitcoin prices and achieves a reasonable RMSE considering the high volatility of cryptocurrency markets.

---

## How to Run
1. Open `crypto_price_prediction.ipynb`
2. Run all cells sequentially
3. View prediction plot and RMSE output

---

## Disclaimer
This project is for educational purposes only and should not be used as financial advice.

---

**Author:** Kunal Sharma
