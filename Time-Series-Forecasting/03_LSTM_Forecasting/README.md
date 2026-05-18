cat > Time-Series-Forecasting/03_LSTM_Forecasting/README.md << 'EOF'
# 📌 Module 03 — LSTM Forecasting

## 🔍 Overview
LSTM (Long Short-Term Memory) is a type of recurrent neural network (RNN)
well-suited for learning patterns in **sequential and time-series data**.

## 🧠 Concepts Covered
- Data normalization with MinMaxScaler
- Creating sliding window sequences (look-back window)
- Building a 2-layer LSTM model with Dropout
- Early stopping to prevent overfitting
- Inverse transforming predictions for evaluation

## 🛠️ Requirements
```bash
pip install tensorflow keras scikit-learn pandas numpy matplotlib
```

## ▶️ How to Run
```bash
jupyter notebook lstm_forecasting.ipynb
```

## 📊 Dataset
Air Passengers Dataset (loaded directly via URL)

## 📈 Expected Output
- Training vs validation loss curve
- Actual vs predicted passengers plot
- MAE and RMSE on test set
EOF