cat > Time-Series-Forecasting/04_Anomaly_Detection/README.md << 'EOF'
# 📌 Module 04 — Time-Series Anomaly Detection

## 🔍 Overview
Anomaly detection identifies unusual data points that deviate significantly
from expected patterns — critical in fraud detection, system monitoring,
and IoT sensor analysis.

## 🧠 Concepts Covered
- Generating synthetic time-series with injected anomalies
- Isolation Forest for unsupervised anomaly detection
- Seasonal decomposition (trend, seasonality, residual)
- Visualising detected anomalies on the time-series

## 🛠️ Requirements
```bash
pip install scikit-learn statsmodels pandas numpy matplotlib
```

## ▶️ How to Run
```bash
jupyter notebook anomaly_detection.ipynb
```

## 📊 Dataset
Synthetically generated time-series with injected anomalies

## 📈 Expected Output
- Time-series plot with anomalies highlighted in red
- Seasonal decomposition subplots
- Count of detected anomalies
EOF