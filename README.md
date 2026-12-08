# Retail Giant – Sales Forecasting Using Time Series Analysis

## Project Overview

This project focuses on analysing historical sales data and developing time series forecasting models to predict future sales for an international online retail business.

The primary objective is to identify the most consistent market segment and develop an accurate sales forecasting model to support inventory planning and cash flow management for the next six months.

The analysis uses the Global Superstore dataset, covering multiple geographical markets and customer segments.

## Business Objectives

- Analyse historical retail sales trends.
- Evaluate performance across 21 Market-Segments.
- Identify the most consistent market segment using the Coefficient of Variation (CV).
- Apply statistical time series forecasting techniques.
- Compare forecasting models using RMSE and MAPE.
- Identify suitable forecasting models for future sales planning.

## Dataset

**Dataset:** Global Superstore

The dataset contains retail transaction records across:

- 7 geographical markets.
- 3 customer segments:
  - Consumer
  - Corporate
  - Home Office
- 21 unique Market-Segment combinations.

## Tools & Technologies

| Category | Technologies |
|---|---|
| Programming | Python |
| Data Manipulation | Pandas, NumPy |
| Data Visualisation | Matplotlib, Seaborn |
| Forecasting | Statistical Time Series Models |
| Evaluation | RMSE, MAPE |
| Environment | Jupyter Notebook |

## Project Methodology

### 1. Data Preparation

- Imported and inspected the Global Superstore dataset.
- Converted Order Date from object to period format.
- Checked data quality and missing values.
- Combined Market and Segment into a single Market-Segment variable.
- Calculated the Coefficient of Variation to evaluate consistency.
- Selected APAC – Consumer for further analysis.

### 2. Exploratory Time Series Analysis

- Analysed historical monthly sales trends.
- Visualised sales fluctuations over time.
- Decomposed the time series into:
  - Trend
  - Seasonality
  - Residual components

### 3. Forecasting Models

**Smoothing Techniques**

- Naive Method
- Simple Average Method
- Simple Moving Average
- Simple Exponential Smoothing
- Holt's Exponential Smoothing
- Holt-Winters Additive
- Holt-Winters Multiplicative

**ARIMA Techniques**

- Autoregressive (AR)
- Moving Average (MA)
- Autoregressive Moving Average (ARMA)
- Autoregressive Integrated Moving Average (ARIMA)
- Seasonal ARIMA (SARIMA)

### 4. Model Evaluation

Forecasting performance was evaluated using:

- **RMSE (Root Mean Squared Error):** Measures the magnitude of forecast errors.
- **MAPE (Mean Absolute Percentage Error):** Measures average percentage forecast error.

## Results & Model Comparison

The following results were obtained during model evaluation.

### Smoothing Techniques

| Model | RMSE | MAPE |
|---|---:|---:|
| Naive | 12,355.97 | 17.47 |
| Simple Average | 24,146.06 | 34.34 |
| Simple Moving Average | 14,756.73 | 15.82 |
| Simple Exponential Smoothing | 14,627.34 | 15.74 |
| Holt's Exponential Smoothing | 18,976.37 | 34.57 |
| **Holt-Winters Additive** | **9,306.82** | **10.17** |
| Holt-Winters Multiplicative | 9,423.23 | 11.43 |

### ARIMA Techniques

| Model | RMSE | MAPE |
|---|---:|---:|
| Autoregressive (AR) | 10,885.28 | 13.58 |
| Moving Average (MA) | 23,380.02 | 33.93 |
| ARMA | 22,654.32 | 32.40 |
| ARIMA | 22,654.32 | 32.40 |
| SARIMA | 9,616.66 | 12.87 |

## Key Findings

1. **Market Segment Selection:** APAC – Consumer was selected based on its lowest Coefficient of Variation (0.522725) among the evaluated market segments.

2. **Best Smoothing Model:** Holt-Winters Additive achieved the lowest RMSE (9,306.82) and MAPE (10.17%) among the evaluated smoothing techniques.

3. **Best ARIMA Model:** SARIMA achieved the lowest RMSE (9,616.66) and MAPE (12.87%) among the evaluated ARIMA techniques.

4. **Overall Best Model:** Holt-Winters Additive demonstrated the strongest forecasting performance based on both evaluation metrics.

## Conclusion

The project demonstrates how statistical time series forecasting techniques can be applied to retail sales data to support business planning and decision-making.

Among the evaluated models, Holt-Winters Additive delivered the best overall forecasting accuracy, while SARIMA performed best within the ARIMA family.

These findings highlight the potential of time series forecasting for improving sales planning, inventory management and cash flow forecasting.

## Repository Structure

```text
retail-giant-sales-forecasting/
│
├── data/
│   └── Global+Superstore+Data.csv
│
├── notebooks/
│   └── Retail_Giant_MS.ipynb
│
├── reports/
│   ├── Assignment.pdf
│   └── Presentation.pptx
│
├── README.md
└── requirements.txt
```

## Author

**Manas Shirsat**

Data Analytics | Python | SQL | Statistical Analysis | Forecasting


Data Manipulation

Pandas, NumPy

Data Visualisation

Matplotlib, Seaborn

Forecasting

Statistical Time Series Models

Evaluation

RMSE, MAPE

Environment

Jupyter Notebook

Project Methodology

1. Data Preparation

Imported and inspected the Global Superstore dataset.

Converted Order Date from object to period format.

Checked data quality and missing values.

Combined Market and Segment into a single Market-Segment variable.

Calculated the Coefficient of Variation to evaluate consistency.

Selected APAC – Consumer for further analysis.

2. Exploratory Time Series Analysis

Analysed historical monthly sales trends.

Visualised sales fluctuations over time.

Decomposed the time series into:

Trend

Seasonality

Residual components

3. Forecasting Models

Smoothing Techniques

Naive Method

Simple Average Method

Simple Moving Average

Simple Exponential Smoothing

Holt's Exponential Smoothing

Holt-Winters Additive

Holt-Winters Multiplicative

ARIMA Techniques

Autoregressive (AR)

Moving Average (MA)

Autoregressive Moving Average (ARMA)

Autoregressive Integrated Moving Average (ARIMA)

Seasonal ARIMA (SARIMA)

4. Model Evaluation

Forecasting performance was evaluated using:

RMSE (Root Mean Squared Error): Measures the magnitude of forecast errors.

MAPE (Mean Absolute Percentage Error): Measures average percentage forecast error.

Results & Model Comparison

The following results were obtained during model evaluation.

Smoothing Techniques

Model

RMSE

MAPE

Naive

12,355.97

17.47

Simple Average

24,146.06

34.34

Simple Moving Average

14,756.73

15.82

Simple Exponential Smoothing

14,627.34

15.74

Holt's Exponential Smoothing

18,976.37

34.57

Holt-Winters Additive

9,306.82

10.17

Holt-Winters Multiplicative

9,423.23

11.43

ARIMA Techniques

Model

RMSE

MAPE

Autoregressive (AR)

10,885.28

13.58

Moving Average (MA)

23,380.02

33.93

ARMA

22,654.32

32.40

ARIMA

22,654.32

32.40

SARIMA

9,616.66

12.87

Key Findings

Market Segment Selection: APAC – Consumer was selected based on its lowest Coefficient of Variation (0.522725) among the evaluated market segments.

Best Smoothing Model: Holt-Winters Additive achieved the lowest RMSE (9,306.82) and MAPE (10.17%) among the evaluated smoothing techniques.

Best ARIMA Model: SARIMA achieved the lowest RMSE (9,616.66) and MAPE (12.87%) among the evaluated ARIMA techniques.

Overall Best Model: Holt-Winters Additive demonstrated the strongest forecasting performance based on both evaluation metrics.

Conclusion

The project demonstrates how statistical time series forecasting techniques can be applied to retail sales data to support business planning and decision-making.

Among the evaluated models, Holt-Winters Additive delivered the best overall forecasting accuracy, while SARIMA performed best within the ARIMA family.

These findings highlight the potential of time series forecasting for improving sales planning, inventory management and cash flow forecasting.

Repository Structure

retail-giant-sales-forecasting/
│
├── data/
│   └── Global+Superstore+Data.csv
│
├── notebooks/
│   └── Retail_Giant_MS.ipynb
│
├── reports/
│  └── Presentation.pptx
│
├── README.md
└── requirements.txt

Author

Manas Shirsat

Data Analytics | Python | SQL | Statistical Analysis | Forecasting

