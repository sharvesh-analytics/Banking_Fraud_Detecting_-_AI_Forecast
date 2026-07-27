# 🏦 Banking Fraud Detection & AI Forecasting Dashboard

[![Domain: Finance](https://img.shields.io/badge/Domain-Banking_%26_Finance-blue?style=for-the-badge&logo=cash-app)](https://github.com/sharvesh-analytics)
[![Power BI](https://img.shields.io/badge/Power_BI-Dashboard-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](https://github.com/sharvesh-analytics)
[![Python](https://img.shields.io/badge/Python-Predictive_AI-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://github.com/sharvesh-analytics)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)

> **An enterprise analytics platform & AI forecasting suite for detecting fraudulent transactions, analyzing risk scores, monitoring customer anomalies, and predicting future transaction trends in banking systems.**

---

## 📸 Executive Dashboard Gallery

<div align="center">
  <img src="Screenshot (15).png" width="48%" alt="Banking Overview Dashboard" />
  <img src="Screenshot (16).png" width="48%" alt="Fraud Analysis & Heatmaps" />
</div>

<br />

<div align="center">
  <img src="Screenshot (17).png" width="31%" alt="Risk Scoring & Anomaly Detection" />
  <img src="Screenshot (18).png" width="31%" alt="Customer Behavior Analytics" />
  <img src="Screenshot (19).png" width="31%" alt="AI Transaction & Fraud Forecasting" />
</div>

---

## 📌 Executive Summary

Financial institutions face billions in fraudulent transaction losses annually. This project provides banking security leads and financial risk analysts with an **interactive Business Intelligence & Predictive Analytics suite** capable of:
- **Real-Time Fraud Detection**: Identifying suspicious transaction channels, high-risk locations, and irregular transaction spikes.
- **Customer Risk Scoring**: Analyzing correlations between account balance, credit scores, login attempt anomalies, and prior fraud history.
- **Predictive AI Forecasting**: Time-series predictive modeling forecasting future fraud trends and transaction volume growth.

---

## 🛠️ Data Architecture & Analytical Workflow

```mermaid
graph TD
    A[Raw Banking Transaction Dataset CSV] --> B[Data Preprocessing & Anomaly Detection]
    B --> C[Statistical Analysis & Risk Scoring Engine]
    C --> D[Power BI Data Modeling & DAX Calculation Measures]
    C --> E[Python Machine Learning & Time-Series Forecasting]
    D --> F[5-Page Interactive Executive Dashboard]
    E --> F
```

---

## 📊 Dashboard Modules & Page Architecture

| Page | Module Name | Focus & Key Insights |
| :--- | :--- | :--- |
| **Page 1** | **Banking Overview** | Overall transaction volume, total fraud count, average risk score, monthly transaction growth, and channel distribution. |
| **Page 2** | **Fraud Analysis** | Fraud vs. safe transaction ratio, fraud heatmaps by city, high-risk transaction types, and fraud value distribution. |
| **Page 3** | **Risk Scoring** | Credit score impact, login attempt anomaly scatterplots, repeat offender detection, and risk factor correlations. |
| **Page 4** | **Customer Behavior** | Demographic age distribution, device breakdown (Mobile/Desktop/ATM), account balance vs. fraud risk. |
| **Page 5** | **AI Forecasting** | Machine learning predictions for future fraud volume, projected transaction growth, and security threat trendlines. |

---

## 📈 Core KPIs Tracked

- **Total Transactions & Volume**: Cumulative transaction count and total monetary value.
- **Fraud Incidence Rate**: Percentage of flagged transactions vs. safe operations.
- **Risk Score Index**: Granular 0–100 risk scoring based on customer historical behavior.
- **Anomaly Detection Metric**: Login attempt spikes and cross-device geolocation switches.

---

## ⚡ Setup & Installation

### Prerequisites
- [Power BI Desktop](https://powerbi.microsoft.com/)
- Python `3.9+` (Pandas, Scikit-Learn, Seaborn)

### 1. Launch Power BI Dashboard
Open [`Banking_Fraud_Detecting_&_AI_Forecast.pbix`](Banking_Fraud_Detecting_&_AI_Forecast.pbix) in Power BI Desktop to inspect dynamic slicers, DAX measures, and interactive tooltips.

### 2. Dataset Exploration
Dataset file: [`banking_fraud_detection_dataset.csv`](banking_fraud_detection_dataset.csv) contains fields including `Transaction ID`, `Customer ID`, `Transaction Amount`, `Device Used`, `Risk Score`, `Fraud Status`, and `Account Balance`.

---

## 📜 License

Distributed under the MIT License. See `LICENSE` for details.

---

<div align="center">
  <sub>Designed & Developed by <b>Sharvesh Pandey</b> | Data Analyst & ML Specialist</sub><br/>
  <a href="https://www.linkedin.com/in/sharvesh-analytics"><b>LinkedIn</b></a> • <a href="https://github.com/sharvesh-analytics"><b>GitHub Profile</b></a>
</div>
