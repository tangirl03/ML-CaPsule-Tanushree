cat > Time-Series-Forecasting/02_Prophet_Forecasting/README.md << 'EOF'
# 📌 Module 02 — Prophet Forecasting

## 🔍 Overview
Prophet is an open-source forecasting library by Meta. It handles
**seasonality, holidays, and trend changes** automatically, making it
easy to use for business forecasting problems.

## 🧠 Concepts Covered
- Formatting data for Prophet (ds/y columns)
- Multiplicative vs additive seasonality
- Generating future dataframes
- Visualising forecast components (trend, seasonality)
- Evaluation using MAE and RMSE

## 🛠️ Requirements
```bash
pip install prophet pandas numpy matplotlib scikit-learn
```

## ▶️ How to Run
```bash
jupyter notebook prophet_forecasting.ipynb
```

## 📊 Dataset
Air Passengers Dataset (loaded directly via URL)

## 📈 Expected Output
- Prophet forecast plot with confidence intervals
- Component breakdown (trend + yearly seasonality)
- MAE and RMSE on test set
EOF