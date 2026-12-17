# ✈️ Aircraft Engine Remaining Useful Life (RUL) Prediction

## 📌 Project Overview

This project focuses on predicting the Remaining Useful Life (RUL) of aircraft engines using Machine Learning and Deep Learning techniques.

The system analyzes historical aircraft engine sensor data to estimate how many operational cycles remain before an engine requires maintenance.

It also incorporates simulated sensor drift detection and uncertainty estimation to support reliable predictive maintenance decisions.

## 🎯 Problem Statement

Unexpected aircraft engine failures can lead to safety risks, operational disruptions, and increased maintenance costs.

Traditional maintenance approaches may not accurately identify the actual health condition of an engine.

This project develops a predictive maintenance system that estimates engine RUL using sensor data and identifies potential sensor drift.

## 🛠️ Technologies Used

- Python
- SQL
- MySQL
- Jupyter Notebook
- Pandas & NumPy
- Scikit-learn
- TensorFlow / Keras
- LSTM (Long Short-Term Memory)
- XGBoost
- Matplotlib & Seaborn
- Power BI

## 📊 Dataset

**NASA C-MAPSS FD001 Dataset**

The dataset contains aircraft engine sensor readings collected over multiple operating cycles.

It includes:
- Engine ID
- Operational cycles
- Operating settings
- 21 sensor measurements
- Actual Remaining Useful Life values

## ⚙️ Project Workflow

1. Dataset collection using NASA C-MAPSS FD001.
2. Data storage and management using MySQL.
3. Exploratory Data Analysis (EDA).
4. Data cleaning and preprocessing.
5. RUL calculation using piecewise linear capping.
6. LSTM and XGBoost model development.
7. Model evaluation using RMSE and MAE.
8. Simulated sensor drift detection.
9. Uncertainty estimation using Monte Carlo simulation.
10. Power BI dashboard development for engine health monitoring.

## 🤖 Machine Learning Models

Two models were developed and evaluated:

- **XGBoost:** Gradient boosting-based machine learning model.
- **LSTM:** Deep learning model used to learn sequential patterns from engine sensor data.

### Model Performance

| Model | RMSE | MAE |
|---|---:|---:|
| XGBoost | 17.6707 | 12.9438 |
| LSTM | 14.3325 | 10.4628 |

LSTM achieved better prediction performance based on the evaluation metrics.

## 🔍 Additional Features

- Simulated sensor drift detection.
- Sensor health monitoring.
- Monte Carlo-based uncertainty estimation.
- Upper and lower RUL prediction bounds.
- Engine health status classification.
- Maintenance priority identification.

## 📈 Power BI Dashboard

The Power BI dashboard provides insights into:

- Overall fleet health.
- Engine-wise RUL predictions.
- Sensor drift severity.
- Maintenance priority.
- Uncertainty ranges.
- Fleet distribution by health status.

## 💡 Project Outcome

The developed system demonstrates how Machine Learning and Deep Learning can support aircraft predictive maintenance by estimating engine remaining useful life, monitoring sensor drift, and helping identify engines that may require maintenance.

## 👩‍💻 Author

**Triphina Raj**

B.E. Computer Science and Engineering

GitHub: https://github.com/triphiraj
