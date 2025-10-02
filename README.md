# QQQ vs Bitcoin: A Comparative Risk and Return Analysis

## 📌 Project Overview

This project analyzes and compares the performance of **Invesco QQQ Trust (QQQ)**, a tech-heavy exchange-traded fund (ETF), and **Bitcoin (BTC-USD)**, the largest cryptocurrency.

The goal is to evaluate the **risk, return, and volatility** of these two investment options, and to determine whether Bitcoin provides higher returns at the cost of greater volatility compared to QQQ.

This project is part of our semester-long data science pipeline assignment, which includes:

1. **Data Acquisition & Preprocessing**
2. **Exploratory Data Analysis (EDA)**
3. **Hypothesis Testing**
4. **Machine Learning / Forecasting**
5. **Visualization and Results Communication**

---

## 👥 Group Members

* Ryan Kemajou
*

---

## 📊 Datasets

**Publicly available historical financial data**:

* **QQQ (Invesco QQQ Trust, ETF)**

  * Source: Yahoo Finance via `yfinance` Python package
  * Ticker: `QQQ`
  * Data: Daily historical prices (Open, High, Low, Close, Volume, Adjusted Close)

* **Bitcoin (BTC-USD)**

  * Source: Yahoo Finance via `yfinance`
  * Ticker: `BTC-USD`
  * Data: Daily historical prices (Open, High, Low, Close, Volume, Adjusted Close)

---

## 🎯 Objectives

* Compare the **cumulative returns** of QQQ vs Bitcoin over time.
* Measure **volatility** (risk) of both assets.
* Conduct **hypothesis testing**: Is Bitcoin statistically more volatile than QQQ?
* Predict future trends with **time series forecasting models** (e.g., ARIMA, Prophet).
* Visualize results with clear, insightful plots.

---

## 📂 Project Structure

```bash
qqq-vs-bitcoin-analysis/
│
├── data/                  # Raw and cleaned datasets
├── notebooks/             # Jupyter Notebooks for analysis
│   ├── 01_data_cleaning.ipynb
│   ├── 02_exploratory_analysis.ipynb
│   ├── 03_hypothesis_testing.ipynb
│   └── 04_forecasting.ipynb
├── results/               # Plots, summary statistics, and reports
├── README.md              # Project documentation
└── requirements.txt       # Python dependencies
```

---

## ⚙️ Tools & Libraries

* Python 3.11+
* pandas, numpy
* matplotlib, seaborn, plotly
* statsmodels (ARIMA, hypothesis testing)
* scikit-learn
* yfinance (data acquisition)
* prophet (forecasting, optional)

---

## 📌 Example Research Questions

1. If someone invested **$1,000 in QQQ vs Bitcoin** in 2020, how much would each investment be worth today?
2. Is Bitcoin’s volatility **significantly higher** than QQQ’s volatility?
3. Do QQQ and Bitcoin move together, or are they **uncorrelated assets**?
4. Can we use **time series forecasting** to predict short-term trends in either QQQ or Bitcoin?

---

## 📈 Expected Deliverables

* **Checkpoint 1 (Oct 3, 2025):** PDF with GitHub repo link, dataset choice, and justification.
* **Checkpoint 2 (Oct 28, 2025):** Jupyter Notebook with preprocessing, cleaning, and exploratory analysis.
* **Final Deliverable (Dec 17, 2025):** Complete tutorial with data pipeline, analysis, machine learning models, and report.

---
