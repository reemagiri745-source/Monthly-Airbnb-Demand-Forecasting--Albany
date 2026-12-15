# Monthly Airbnb Demand Forecasting – Albany, NY

A time series forecasting project that predicts monthly Airbnb demand in **Albany, New York**. It compares **11 statistical, regression, and machine learning models**. A **Neural Network Autoregression (NNAR)** model performed best, with **RMSE 0.111 and MAPE 1.53%**, and produced a 6-month demand forecast.

## Objective

- Forecast monthly Airbnb demand in Albany, NY
- Compare forecasting accuracy across baseline, statistical, regression, and machine learning models
- Pick the best model for short-term prediction

## Data

- **Source:** [Inside Airbnb](https://insideairbnb.com/) review records for Albany, NY
- **Demand proxy:** reviews aggregated by month
- **Preparation:**
  - Log transformation to stabilize variance
  - Focus on recent data to reflect current trends
  - No missing values or significant outliers after preprocessing
  - Stationarity tests showed differencing was needed
  - ACF and PACF plots used to study autocorrelation

## Time series structure

Decomposition showed:
- **Trend:** gradual increase in demand over time
- **Seasonality:** strong, repeating monthly patterns
- **Remainder:** irregular fluctuations and noise

## Models compared

| Type | Models |
| --- | --- |
| Baseline | Mean, Naïve, Seasonal Naïve, Drift |
| Statistical | ARIMA, Auto ARIMA, SARIMA (manual), ETS |
| Regression | TSLM (trend + seasonal dummies) |
| Machine learning | NNAR (neural network), Prophet |
| Multivariate | VAR (relationships across listings) |

## Results

| Rank | Model | RMSE | MAE | MAPE (%) | MASE |
| --- | --- | --- | --- | --- | --- |
| 1 | **NNAR** | **0.111** | **0.095** | **1.53** | **0.167** |
| 2 | Seasonal Naïve | 0.173 | 0.157 | 2.50 | 0.276 |
| 3 | SARIMA (manual) | 0.266 | 0.238 | 3.85 | 0.418 |
| 4 | Prophet | 0.307 | 0.283 | 4.58 | 0.498 |
| 5 | ETS | 0.373 | 0.293 | 4.83 | 0.515 |
| 6 | Naïve | 0.380 | 0.300 | 4.94 | 0.527 |
| 7 | ARIMA / Auto ARIMA | 0.473 | 0.376 | 6.20 | 0.662 |
| 9 | Drift | 0.548 | 0.452 | 7.42 | 0.795 |
| 10 | TSLM | 0.725 | 0.713 | 11.5 | 1.25 |
| 11 | Mean | 1.73 | 1.71 | 27.2 | 3.01 |

VAR was used to study relationships between listings. It isn't directly comparable to the single-series models, so it isn't ranked.

## Key insights

- **NNAR beat every model.** Capturing nonlinear patterns mattered for this data.
- **Seasonal Naïve came second.** Seasonality is the dominant pattern.
- **ARIMA underperformed.** The data has little linear structure.
- **More complex models didn't help.** SARIMA and Prophet did not beat simpler approaches.
- **Data structure matters more than model complexity.**

## Final forecast

The NNAR model forecasts the **next 6 months**, showing a gradual increase in Airbnb demand that follows the historical trend and seasonality. This can support planning, pricing, and strategy decisions for hosts and hospitality businesses.

## Tools

- **Language:** R
- **Methods:** time series decomposition, stationarity testing, ACF/PACF analysis, ARIMA/SARIMA, ETS, TSLM, NNAR, Prophet, VAR
- **Accuracy metrics:** RMSE, MAE, MAPE, MASE

## Limitations and future work

- Reviews are a proxy and may not fully represent actual bookings.
- External factors such as price and local events were not included.
- The small dataset limits complex models.
- Next steps: add explanatory variables and try hybrid models.

## Repository structure

```
├── Monthly_Airbnb_Demand_Forecasting_-Albany.pptx   # project presentation: data, models, results
└── README.md
```

## Author

**Reema Giri**, M.S. Data Analytics, Oklahoma City University
Course project for IT 5413 Forecasting (April 2026)
