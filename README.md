# Predictive-Maintainence-using-Data-Analysis-and-Time-Series-Forecasting
# 🛠️ Predictive Maintenance: Time-Series Forecasting

## Project Description

This project focuses on building a **Predictive Maintenance** solution for industrial machinery. Instead of relying on traditional scheduled maintenance or waiting for machine breakdowns, we use **time-series forecasting** and **Machine Learning** to anticipate failures before they occur.

By analyzing hourly telemetry data (voltage, rotation, pressure, and vibration) from **100 machines** over a **one-year period (876,100 data points)**, an **LSTM (Long Short-Term Memory) neural network** model was trained. The model learns the normal operating patterns and flags anomalies, allowing maintenance teams to intervene early, significantly **reducing unexpected downtime, costs, and potential damage**.

The final model successfully learned the sensor data trends, demonstrating the capability to **forecast failures ahead of time**.

---

## ⚙️ Key Technical & Numerical Summary

### 1. Model & Architecture
| Parameter | Value/Description |
| :--- | :--- |
| **Model Type** | **LSTM** (Long Short-Term Memory) Neural Network |
| **Prediction Goal** | Time-series forecasting of sensor values |
| **Input Sequence Length** | Last **5 hours** of sensor data |
| **Output Prediction** | Forecast for the **next 1 hour** |
| **LSTM Layers** | **2** layers |
| **LSTM Units** | **50** units per layer |
| **Activation Function** | `tanh` |
| **Dropout Rate** | **0.2** |
| **Scaling Method** | **Min-Max Scaling** |
| **Key Input Features**| Pressure + **One-Hot Encoded Hour-of-Day** |

### 2. Dataset & Features
| Statistic | Value | Notes |
| :--- | :--- | :--- |
| **Total Datasets Used**| **5** (including `telemetry.csv`, `failures.csv`, etc.) |
| **Data Duration** | **1 year** (2015-01-01 to 2016-01-01) |
| **Total Telemetry Rows** | **876,100** (Hourly data) |
| **Unique Machines** | **100** |
| **Failure Sequences** | $\approx \mathbf{667}$ events logged |
| **Data Quality** | **0** Null values, **0** duplicate rows in `telemetry.csv` |
| **Average Pressure** | $\approx \mathbf{100}$ PSI (from EDA) |
| **Pressure Range** | $\approx \mathbf{51}$ PSI to $\approx \mathbf{186}$ PSI |

### 3. Training & Evaluation
| Metric | Value | Context |
| :--- | :--- | :--- |
| **Train/Validation Split** | **80%** Train / **20%** Validation | Split was *not* shuffled to preserve time-series order. |
| **Evaluation Metric** | **Mean Squared Error (MSE)** |
| **Maximum Epochs** | **500** (Full Run) |
| **Early Stopping Epochs**| **200** (Used during final training run) |
| **Final Loss (MSE)** | $\mathbf{0.0036}$ | Loss after 500 epochs on the training set. |
| **Validation Loss (MSE)**| $\approx \mathbf{0.005}$ | Loss observed with early stopping. |

---


---

## ➡️ Next Steps

* **Feature Expansion:** Incorporate other sensor data (e.g., vibration, voltage) into the LSTM input.
* **Multi-Step Forecasting:** Extend the prediction window to forecast failure further in advance (e.g., days instead of hours).
* **Deployment:** Containerize the model for real-time inference on streaming sensor data.
