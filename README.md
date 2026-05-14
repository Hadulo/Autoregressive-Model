# Auto-Regressive Model

Time Series Analysis and Auto-Regressive (AR) Modeling using R.

---

## Overview

This project demonstrates the process of building and evaluating Auto-Regressive (AR) models for time series forecasting using the built-in `sunspot.year` dataset in R.

The workflow includes:

- Testing for stationarity using the Augmented Dickey-Fuller (ADF) test
- Visualizing autocorrelation structures using ACF and PACF plots
- Identifying an appropriate AR(p) model
- Fitting AR models
- Comparing multiple AR models using:
  - RMSE
  - AIC
  - BIC
- Selecting the best forecasting model

The analysis concludes that the **AR(2)** model provides the best balance between accuracy and model simplicity.

---

## Objectives

The project aims to:

- Understand time series stationarity
- Apply the Augmented Dickey-Fuller (ADF) test
- Analyze autocorrelation patterns
- Identify suitable AR models
- Compare model performance using statistical evaluation metrics
- Select the most appropriate forecasting model

---

## Technologies & Libraries Used

| Package | Purpose |
|---|---|
| `tseries` | Performs the Augmented Dickey-Fuller (ADF) test |
| `stats` | Time series modeling functions such as `arima()`, `acf()`, and `pacf()` |

---

## Dataset

The project uses the built-in R dataset:

```r
sunspot.year
```

The dataset contains annual sunspot activity observations over time and is commonly used for time series modeling demonstrations.

---

## Project Workflow

### 1. Load Required Library

```r
library(tseries)
```

The `tseries` package is used for stationarity testing.

---

### 2. Load and Visualize the Time Series

```r
ts_data <- sunspot.year

plot(ts_data, main = "Time Series")
```

The plot helps visualize trends, cycles, and fluctuations in the data.

Observation:

- The series fluctuates cyclically
- No strong long-term upward or downward trend is visible

---

## Stationarity Testing

### Augmented Dickey-Fuller (ADF) Test

```r
adf_test <- adf.test(ts_data)

print(adf_test)
```

### Interpretation

The ADF test checks:

- **Null Hypothesis (H₀):** The series has a unit root (non-stationary)
- **Alternative Hypothesis (H₁):** The series is stationary

### Results

- p-value = 0.01
- Since p-value < 0.05:
  - Reject the null hypothesis
  - Conclude that the series is stationary

### Conclusion

The series satisfies the stationarity requirement for AR modeling.

---

## ACF and PACF Analysis

### Generate ACF and PACF Plots

```r
acf(ts_data, main = "ACF Plot")
pacf(ts_data, main = "PACF Plot")
```

---

### ACF Interpretation

The ACF plot shows:

- Slow decay (tailing off)
- Indicates autoregressive behavior

---

### PACF Interpretation

The PACF plot shows:

- Significant spikes at lag 1 and lag 2
- Sharp cutoff after lag 2

This suggests an:

## AR(2) Model

---

## Model Identification

Based on the PACF cutoff pattern, the suitable model is:

```text
AR(2)
```

The sharp decline after lag 2 indicates that only the first two lags contribute significantly.

---

## Fitting the AR(2) Model

```r
model_ar2 <- arima(ts_data, order = c(2,0,0))

model_ar2
```

---

## Extracting Model Parameters

```r
model_ar2$coef
```

### Estimated Model

```math
X_t = 1.3886X_{t-1} - 0.6906X_{t-2} + \epsilon_t
```

---

## Interpretation of Parameters

### AR(1) Coefficient: 1.3886

- Positive coefficient
- Indicates persistence in sunspot activity
- High activity in the previous year tends to continue

### AR(2) Coefficient: -0.6906

- Negative coefficient
- Introduces a correction effect
- Extremely high activity two years earlier predicts slightly lower activity now

### Statistical Significance

Both coefficients are statistically significant because:

- Standard errors are relatively small
- Coefficients are substantially different from zero

---

## Additional Models

To compare performance, two additional models are fitted:

### AR(1)

```r
model_ar1 <- arima(ts_data, order = c(1,0,0))
```

### AR(3)

```r
model_ar3 <- arima(ts_data, order = c(3,0,0))
```

---

## Model Evaluation

### RMSE Function

```r
rmse <- function(actual, predicted){
  sqrt(mean((actual - predicted)^2))
}
```

---

### Generate Predictions

```r
pred_ar1 <- ts_data - residuals(model_ar1)
pred_ar2 <- ts_data - residuals(model_ar2)
pred_ar3 <- ts_data - residuals(model_ar3)
```

---

### Calculate RMSE

```r
rmse_ar1 <- rmse(ts_data, pred_ar1)
rmse_ar2 <- rmse(ts_data, pred_ar2)
rmse_ar3 <- rmse(ts_data, pred_ar3)
```

---

### Compare Models

```r
cat("AR(1): RMSE =", rmse_ar1,
    "AIC =", AIC(model_ar1),
    "BIC =", BIC(model_ar1), "\n")

cat("AR(2): RMSE =", rmse_ar2,
    "AIC =", AIC(model_ar2),
    "BIC =", BIC(model_ar2), "\n")

cat("AR(3): RMSE =", rmse_ar3,
    "AIC =", AIC(model_ar3),
    "BIC =", BIC(model_ar3), "\n")
```

---

## Model Comparison Results

| Model | RMSE | Interpretation |
|---|---|---|
| AR(1) | 22.65 | Higher prediction error |
| AR(2) | 16.54 | Significant improvement |
| AR(3) | 16.44 | Minimal improvement |

---

## AIC and BIC Analysis

### AR(1)

- High AIC and BIC values
- Indicates poorer model fit

### AR(2)

- Large reduction in AIC
- Better predictive accuracy
- Good balance between fit and complexity

### AR(3)

- Only tiny RMSE improvement
- BIC increases slightly
- Additional parameter not justified

---

## Why BIC Matters

BIC penalizes model complexity more heavily than AIC.

The increase in BIC for AR(3) suggests:

- The third lag adds unnecessary complexity
- Forecast improvement is negligible
- Simpler models are preferable when accuracy gains are minimal

---

## Final Conclusion

The **AR(2)** model is selected as the best model because:

- It substantially improves prediction accuracy over AR(1)
- It achieves lower AIC and BIC values
- It captures most of the predictive structure
- It avoids unnecessary complexity present in AR(3)

Thus, AR(2) provides the best balance between:

- Accuracy
- Simplicity
- Forecast reliability

---

## File Structure

```text
AutoRegressiveModel/
│
├── Auto_Regressive_Model.Rmd
├── README.md
│
├── outputs/
│   ├── acf_pacf_plots/
│   ├── model_results/
│   └── evaluation_metrics/
│
└── figures/
```

---

## Installation

Install required packages:

```r
install.packages("tseries")
```

---

## Running the Project

1. Open the `.Rmd` file in RStudio
2. Run the code chunks sequentially
3. Knit the document to HTML

---

## Outputs

The project produces:

- Time series plots
- ACF and PACF plots
- AR model summaries
- RMSE calculations
- AIC and BIC comparisons
- Model evaluation results

---

## Future Improvements

Potential extensions include:

- ARIMA modeling
- Seasonal ARIMA (SARIMA)
- Forecast visualization
- Cross-validation for forecasting accuracy
- Automatic model selection using `auto.arima()`

---

## Authors

**Group1**

---

## License

This project is intended for academic and educational purposes.
