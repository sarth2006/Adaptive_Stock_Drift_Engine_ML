# 📈 Adaptive Stock Drift Engine

Adaptive_Stock_Drift_Engine is a Python-based project that analyzes
historical stock price data and detects concept drift using the ADWIN
algorithm.

The goal of this project is to explore how statistical drift detection
can be applied to financial time-series data.

------------------------------------------------------------------------

## 📌 What This Project Does

-   Downloads historical stock data using `yfinance`
-   Computes basic technical indicators:
    -   Daily Returns
    -   RSI (14-period)
    -   EMA (10 & 20)
-   Applies ADWIN (Adaptive Windowing) to detect drift in stock returns
-   Visualizes detected drift points on the stock price chart

This project focuses on experimenting with drift detection in
non-stationary financial data.

------------------------------------------------------------------------

## 🛠 Tech Stack

-   Python\
-   Pandas\
-   NumPy\
-   Matplotlib\
-   yfinance\
-   ta (technical indicators)\
-   river (ADWIN implementation)

------------------------------------------------------------------------

## 📊 Methodology

### 1️⃣ Data Collection

Historical stock price data is downloaded using:

``` python
yf.download(ticker, start="YYYY-MM-DD", end="YYYY-MM-DD")
```

### 2️⃣ Feature Engineering

The following features are created:

-   Daily return using `pct_change()`
-   RSI (Relative Strength Index)
-   EMA (10-period and 20-period)

Missing values generated during indicator calculation are removed using:

``` python
df = df.dropna()
```

### 3️⃣ Drift Detection

ADWIN is applied on the return series to monitor distribution changes
over time.

When ADWIN detects a statistically significant shift, the index is
stored as a drift point.

### 4️⃣ Visualization

Drift points are plotted on the stock price chart using vertical markers
for interpretation.

------------------------------------------------------------------------

## ▶ How to Run

1.  Install dependencies:

``` bash
pip install -r requirements.txt
```

2.  Open the notebook and run all cells:

``` bash
jupyter notebook
```

------------------------------------------------------------------------

## 📂 Project Structure

    Adaptive_Stock_Drift_Engine/
    │
    ├── drift_analysis.ipynb
    ├── requirements.txt
    └── README.md

(Current implementation is notebook-based.)

------------------------------------------------------------------------

## 📎 Notes

-   Drift detection is applied on historical data (not live streaming).
-   The project is intended for experimentation and learning purposes.
-   No trading strategy or performance evaluation is implemented.

------------------------------------------------------------------------

## 👤 Author

Sarth Kaushik\
IIT Delhi
