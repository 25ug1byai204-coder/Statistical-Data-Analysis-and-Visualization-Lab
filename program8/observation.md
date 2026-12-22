# Lab Program 8

## Experiment: Time Series Analysis – Decomposition, Smoothing and ARIMA

### Aim
To perform time series analysis using decomposition, moving average smoothing, exponential smoothing, stationarity testing, ACF and PACF plots, and ARIMA modelling using Python.

### Description

Time series analysis is a statistical technique used to analyze data collected over a period of time and identify patterns, trends, and seasonal variations. In this experiment, the following techniques are implemented:

1. **Time Series Decomposition:** Divides a time series into trend, seasonal, and residual components using additive decomposition with a seasonal period of 12 months.

2. **Moving Average Smoothing:** Calculates moving averages using window sizes of 3, 6, and 12 to smooth fluctuations in the data.

3. **Exponential Smoothing:** Uses the Holt-Winters additive method to estimate trend and seasonal patterns and calculate RMSE.

4. **Stationarity Test (ADF Test):** Uses the Augmented Dickey-Fuller test to check whether the time series is stationary. The original series and first-differenced series are tested.

5. **ACF and PACF Analysis:** Uses Autocorrelation Function (ACF) and Partial Autocorrelation Function (PACF) plots to study correlations and identify suitable AR and MA model orders.

6. **ARIMA Model:** Applies an ARIMA model with order (1,1,1) and seasonal order (1,1,1,12) to forecast the next 12 months of data.

7. **Forecast Evaluation:** Evaluates forecasting performance using RMSE (Root Mean Square Error) and MAPE (Mean Absolute Percentage Error). AIC and BIC are also calculated to assess the model.

### Python Libraries Used
- **NumPy:** For numerical calculations and generating data.
- **Pandas:** For handling time series data and date indexing.
- **Matplotlib:** For plotting graphs and visualizing results.
- **Statsmodels:** For decomposition, ADF testing, smoothing, ACF, PACF, and ARIMA modelling.

### Conclusion
The experiment demonstrates time series analysis using Python. Decomposition helps identify trend, seasonal, and residual components. Moving average and exponential smoothing help reduce fluctuations in the data. The ADF test checks stationarity, while ACF and PACF plots help identify model orders. Finally, the seasonal ARIMA model is used to forecast future values, and its performance is evaluated using RMSE and MAPE.
