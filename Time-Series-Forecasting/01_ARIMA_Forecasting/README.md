cat > Time-Series-Forecasting/01_ARIMA_Forecasting/README.md << 'EOF'
# 📌 Module 01 — ARIMA Forecasting

## 🔍 Overview
ARIMA (AutoRegressive Integrated Moving Average) is a classical statistical
method for time-series forecasting. It works best on **univariate, stationary**
time-series data.

## 🧠 Concepts Covered
- Stationarity and the ADF (Augmented Dickey-Fuller) test
- Differencing to make data stationary
- ACF and PACF plots to choose p, d, q parameters
- Fitting ARIMA and generating forecasts
- Evaluation using MAE and RMSE

## 🛠️ Requirements
```bash
pip install pandas numpy matplotlib statsmodels scikit-learn
```

## ▶️ How to Run
```bash
jupyter notebook arima_forecasting.ipynb
```

## 📊 Dataset
Air Passengers Dataset (loaded directly via URL — no download needed)

## 📈 Expected Output
- Stationarity test result
- Original time-series plot
- ARIMA forecast vs actual plot
- MAE and RMSE metrics
EOF