cat > Time-Series-Forecasting/05_Model_Evaluation/README.md << 'EOF'
# 📌 Module 05 — Model Evaluation & Comparison

## 🔍 Overview
A side-by-side comparison of ARIMA, Prophet, and LSTM using standard
forecasting metrics to help choose the right model for a given problem.

## 🧠 Concepts Covered
- MAE (Mean Absolute Error)
- RMSE (Root Mean Squared Error)
- MAPE (Mean Absolute Percentage Error)
- Bar chart metric comparison across models
- Overlay plot of all model predictions vs actual

## 🛠️ Requirements
```bash
pip install scikit-learn pandas numpy matplotlib
```

## ▶️ How to Run
```bash
jupyter notebook model_comparison.ipynb
```

## 📈 Expected Output
- Metrics table (MAE, RMSE, MAPE) for all 3 models
- Bar chart comparison across metrics
- Overlay line plot of all models vs actual values
EOF