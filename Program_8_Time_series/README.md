# Program 8: Time Series Analysis – Decomposition, Smoothing & ARMA Modelling

## Aim
To analyze time series data by decomposing it into different components, applying smoothing techniques, testing stationarity, and fitting ARMA-based models for forecasting future values.

## Objectives
- To understand the concepts and characteristics of time series data.
- To identify trend, seasonal, cyclical and irregular components.
- To perform time series decomposition to study individual components.
- To apply smoothing techniques to reduce fluctuations and identify underlying patterns.
- To understand and test the stationarity of time series data.
- To analyze autocorrelation and partial autocorrelation.
- To fit ARMA models for time series forecasting.
- To evaluate model performance and interpret forecasting results.

## Theory

### 1. Time Series Analysis
Time series analysis is a statistical technique used to analyze data collected over regular intervals of time. It helps identify patterns, trends and relationships in historical data to forecast future values.

Examples include daily temperatures, monthly sales, stock prices and website traffic.

### 2. Components of Time Series
A time series generally consists of four components:

- **Trend:** Represents the long-term upward or downward movement in data.
- **Seasonality:** Refers to repeating patterns occurring at fixed time intervals.
- **Cyclical Variation:** Represents fluctuations over longer periods, often associated with economic or business cycles.
- **Irregular Variation:** Represents unpredictable changes caused by random or unexpected events.

### 3. Time Series Decomposition
Time series decomposition is the process of separating a time series into its individual components to understand the underlying patterns.

Two commonly used models are:

**Additive Model:**

Y(t) = T(t) + S(t) + C(t) + I(t)

**Multiplicative Model:**

Y(t) = T(t) × S(t) × C(t) × I(t)

Where:
- Y(t) = Observed time series
- T(t) = Trend component
- S(t) = Seasonal component
- C(t) = Cyclical component
- I(t) = Irregular component

### 4. Smoothing Techniques
Smoothing techniques are used to reduce random fluctuations in time series data and identify underlying trends.

Common techniques include:

- **Moving Average:** Calculates averages over a fixed number of observations to smooth short-term fluctuations.
- **Exponential Smoothing:** Assigns greater importance to recent observations using exponentially decreasing weights.

### 5. Stationarity
A time series is stationary when its statistical properties, such as mean and variance, remain approximately constant over time, and its autocovariance depends only on the time lag.

Stationarity is important for building reliable ARMA models.

### 6. Autocorrelation Function (ACF)
ACF measures the correlation between a time series and its previous observations at different time lags. It helps identify patterns and determine the appropriate model parameters.

### 7. Partial Autocorrelation Function (PACF)
PACF measures the direct relationship between a time series and its lagged values after removing the effects of intermediate lags. It helps in selecting autoregressive model orders.

### 8. ARMA Modelling
ARMA (AutoRegressive Moving Average) is a statistical model used to analyze and forecast stationary time series data.

It combines two components:

- **AR (AutoRegressive):** Uses previous observations to predict future values.
- **MA (Moving Average):** Uses previous forecast errors to estimate future values.

An ARMA model is represented as ARMA(p, q), where:
- p = Order of the autoregressive component.
- q = Order of the moving average component.

ARMA models are useful for identifying patterns and forecasting future observations.

### 9. Time Series Forecasting
Forecasting involves predicting future values based on historical observations and identified time series patterns. ARMA models can be used to generate forecasts and understand future trends.

## Libraries Used
- **NumPy:** For numerical computations and array operations.
- **Matplotlib:** For plotting time series data, decomposition components and forecasts.
- **SciPy:** For statistical and numerical computations.
- **Statsmodels:** For time series decomposition, smoothing, stationarity testing, ACF, PACF and ARMA modelling.

## Methodology
1. Import the required Python libraries.
2. Create or load a time series dataset.
3. Visualize the original time series using a line plot.
4. Decompose the time series into trend, seasonal and residual components.
5. Apply moving average and exponential smoothing techniques.
6. Check the stationarity of the time series.
7. Perform stationarity testing using appropriate statistical methods.
8. Plot ACF and PACF to study autocorrelation patterns.
9. Identify suitable ARMA model parameters.
10. Fit an ARMA model to the time series data.
11. Generate forecasts for future observations.
12. Visualize the actual and forecasted values.
13. Interpret the results and draw conclusions.

## Expected Outputs
- Original time series visualization.
- Trend, seasonal and residual decomposition plots.
- Moving average smoothing results.
- Exponential smoothing results.
- Stationarity test results.
- ACF and PACF plots.
- Fitted ARMA model summary.
- Forecasted future values.
- Actual versus predicted time series plot.
- Statistical interpretation and final conclusion.

## Applications
- **Finance:** Analyzing historical stock prices and financial trends.
- **Business:** Forecasting monthly sales and product demand.
- **Healthcare:** Analyzing patient visits and disease trends over time.
- **Weather Forecasting:** Studying temperature and rainfall patterns.
- **E-commerce:** Predicting website traffic and customer demand.
- **Machine Learning:** Understanding sequential data and developing forecasting models.

## Conclusion
Time series analysis helps understand historical data patterns and forecast future observations. Decomposition separates the data into meaningful components, while smoothing techniques reduce random fluctuations. Stationarity testing, ACF and PACF analysis help identify suitable ARMA models. These techniques provide valuable insights for analyzing time-dependent data and making reliable forecasts.

## Course Outcome
**CO5:** Model and forecast time-dependent data using time series decomposition, smoothing techniques, and ARIMA-based models for practical applications.
