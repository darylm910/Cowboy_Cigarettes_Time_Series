# Cowboy Cigarettes Time Series Forecasting

A time series forecasting project completed as part of the Springboard Data Science Career Track. This project explores monthly cigarette sales using classical time series analysis techniques, including stationarity testing, time series decomposition, data transformation, ARIMA model selection, and forecasting.

## Project Overview

The objective of this project is to build a forecasting model capable of predicting future monthly cigarette sales from historical observations. The analysis follows the traditional Box-Jenkins methodology:

- Explore and visualize the time series
- Decompose the series into trend, seasonal, and residual components
- Test for stationarity using the KPSS test
- Apply logarithmic transformation and differencing to achieve stationarity
- Search for the optimal ARIMA model
- Forecast future cigarette sales

## Dataset

The dataset contains monthly cigarette sales from 1949 through 1960.

During exploratory analysis, it was observed that every observation contained a constant offset of **1,000,000**, which obscured interpretation of the multiplicative decomposition. Because a constant offset contributes no information about trend, seasonality, or variability, it was removed prior to analysis. This preprocessing step restored meaningful multiplicative behavior while preserving the underlying time series structure.

## Methods

The project includes:

- Exploratory time series visualization
- Additive and multiplicative decomposition
- KPSS stationarity testing
- Logarithmic transformation
- First-order differencing
- Grid search over ARIMA(p,d,q) models
- Walk-forward validation using Mean Squared Error (MSE)
- Forecasting future monthly sales

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Statsmodels
- Scikit-learn
- Jupyter Notebook

## Repository Structure

```
├── Cowboy_Cigarettes_Time_Series.ipynb
├── CowboyCigsData.csv
└── README.md
```

## Results

The analysis demonstrated that the original series exhibited both a strong upward trend and increasing seasonal variation. After removing the constant offset, applying a logarithmic transformation, and first-order differencing, the series was approximately stationary and suitable for ARIMA modeling.

A grid search identified the best-performing ARIMA model among the evaluated parameter combinations, and the final model was used to generate forecasts for future monthly cigarette sales.

## Author

**Daryl Morris**

Springboard Data Science Career Track