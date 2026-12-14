
# Microsoft Stock Price Forecasting

**University of Westminster | 6BUIS017W — CRM & CM with Business Intelligence**

**Coursework 2:** Predictive Modelling and Change Management in Financial Technology

**Student ID:** w2054873

## Project Overview

Task A investigates whether historical technical indicators can predict Microsoft's next-trading-day adjusted closing price.

Linear Regression, Ridge Regression and Random Forest Regression are compared against a naïve baseline. Supplementary experiments investigate feature selection, hyperparameter optimisation and price change prediction to determine whether forecasting accuracy can be improved.

## Dataset

| Item | Description |
|---|---|
| Source | Yahoo Finance via yfinance |
| Ticker | MSFT |
| Extraction time | 2026-12-06 02:06 UTC |
| Study period | 1 January 2021–31 December 2025 |
| Observed trading dates | 4 January 2021–31 December 2025 |
| Price field | Adjusted Close (USD) |
| Raw observations | 1,255 |
| Missing values | 0 |
| Duplicate dates | 0 |
| Corporate actions | 20 dividends; no stock splits |
| Indicator-ready observations | 1,206 |
| Modelling observations | 1,205 |
| Primary target | Next-trading-day adjusted closing price |
| Alternative target | Next-trading-day price change |

Non-trading days are not filled or inserted. Initial observations without sufficient indicator history and the final observation without a next-day target are excluded.

The frozen dataset is retained to support reproducibility.

## Coursework Coverage

| Section | Implementation |
|---|---|
| A1 | Five-year price trend, volatility, drawdown, annual performance and return distribution |
| A2 | MA20, EMA20, MA50 and RSI14 calculations, validation and sample data |
| A3 | Chronological training and testing split with leakage prevention |
| A4 | Linear Regression using MA20 and MA50, with supplementary OLS and Ridge tuning |
| A5 | Actual versus predicted prices, MAE, RMSE, R² and naïve baseline |
| A6 | Fitted intercept, coefficients and regression equation |
| A7 | Random Forest using four indicators, hyperparameter tuning and comparative evaluation |

## Technical Indicators

| Indicator | Description |
|---|---|
| MA20 | 20-day Simple Moving Average |
| EMA20 | 20-day Exponential Moving Average |
| MA50 | 50-day Simple Moving Average |
| RSI14 | 14-day Relative Strength Index |

All indicators use current and historical observations without incorporating future prices.

## Training and Testing

| Dataset | Observations | Target period |
|---|---:|---|
| Training | 955 (79.25%) | March 2021–December 2024 |
| Testing | 250 (20.75%) | January–December 2025 |

The chronological split uses a target-date cutoff of 1 January 2025.

All model selection and hyperparameter searches use five-fold expanding-window TimeSeriesSplit cross-validation with a one-observation gap and mean validation MAE as the selection criterion.

Forecasts are generated one trading day ahead using information available at the current trading day's close.

## Original Models and Hyperparameter Tuning

### Linear Regression

Features: MA20 and MA50.

| Hyperparameter | Values tested | Selected value |
|---|---|---|
| fit_intercept | True, False | False |

- Configurations: 2
- Validation fits: 10
- Best validation MAE: $10.9006

### Ridge Regression

Features: MA20 and MA50.

| Hyperparameter | Values tested | Selected value |
|---|---|---|
| alpha | 0.001, 0.01, 0.1, 1, 10, 100, 1000 | 0.001 |

StandardScaler is incorporated into a pipeline to prevent preprocessing leakage during cross-validation.

- Configurations: 7
- Validation fits: 35
- Best validation MAE: $11.2489

### Random Forest Regression

Features: MA20, EMA20, MA50 and RSI14.

| Hyperparameter | Values tested | Selected value |
|---|---|---|
| max_depth | 5, 10, None | 10 |
| min_samples_leaf | 1, 5, 10 | 5 |
| max_features | 1.0, sqrt | 1.0 |
| n_estimators | Fixed at 200 | 200 |
| random_state | Fixed at 42 | 42 |

- Configurations: 18
- Validation fits: 90
- Best validation MAE: $18.6421

## Supplementary Experiments

### Experiment 1 — Exhaustive Feature Selection

All 15 non-empty combinations of the four technical indicators are evaluated using Linear Regression and Random Forest.

- Feature combinations: 15
- Model configurations: 30
- Validation fits: 150

| Model | Original validation MAE | Best validation MAE | Selected features | Reduction |
|---|---:|---:|---|---:|
| Linear Regression | 11.2489 | 4.9528 | MA20, EMA20, RSI14 | 55.97% |
| Random Forest | 19.0847 | 16.6720 | EMA20, RSI14 | 12.64% |

The original Linear Regression uses two indicators, while the original untuned Random Forest uses four indicators.

Both selected feature sets exclude MA50, demonstrating that additional indicators do not necessarily improve forecasting performance.

### Experiment 2 — Expanded Random Forest Tuning

The expanded search compares the original four-indicator feature set with the selected two-indicator feature set.

| Hyperparameter | Values tested |
|---|---|
| n_estimators | 100, 200, 300 |
| max_depth | 5, 10, None |
| min_samples_leaf | 1, 5, 10 |
| max_features | 1.0, sqrt |

- Configurations per feature set: 54
- Total configurations: 108
- Validation fits: 540

| Experiment | Validation MAE |
|---|---:|
| Original untuned Random Forest | 19.0847 |
| Original tuned Random Forest | 18.6421 |
| Selected features, untuned | 16.6720 |
| Expanded tuning, four indicators | 18.6421 |
| Expanded tuning, two indicators | 16.6348 |

Best expanded Random Forest configuration:

| Parameter | Selected value |
|---|---|
| Features | EMA20, RSI14 |
| n_estimators | 300 |
| max_depth | None |
| min_samples_leaf | 1 |
| max_features | 1.0 |
| random_state | 42 |

The selected configuration reduces validation MAE by approximately 10.77% compared with the original tuned Random Forest.

### Experiment 3 — Price Change Prediction

Instead of directly predicting tomorrow's adjusted closing price, the models predict the difference between tomorrow's price and today's price.

Target:

    Price change = Next-day price - Current price

Forecast reconstruction:

    Predicted next-day price = Current price + Predicted change

| Model | Target | Validation MAE |
|---|---|---:|
| Naïve | Zero price change | 3.9472 |
| Linear Regression | Price change | 4.0523 |
| Linear Regression | Absolute price | 4.9528 |
| Random Forest | Price change | 5.3316 |
| Random Forest | Absolute price | 16.6348 |

Using the same selected features and model settings, price change prediction reduces validation MAE by approximately 18.18% for Linear Regression and 67.95% for Random Forest.

The naïve baseline remains the strongest validation benchmark.

## Experimental Summary

| Experiment | Validation fits |
|---|---:|
| Original Linear Regression tuning | 10 |
| Ridge Regression tuning | 35 |
| Original Random Forest tuning | 90 |
| Controlled two-versus-four feature experiment | 20 |
| Exhaustive feature selection | 150 |
| Expanded Random Forest tuning | 540 |
| Price change model comparison | 20 |
| Total | 865 |

The total excludes final model refits and naïve baseline calculations.

## Final Test Performance

All nine forecasting approaches are evaluated using the same 250 target dates in 2025.

| Model | MAE (USD) | RMSE (USD) | R² |
|---|---:|---:|---:|
| Naïve baseline | 4.4716 | 6.4727 | 0.9836 |
| Linear Regression — Price change | 4.4858 | 6.4756 | 0.9836 |
| Selected Linear Regression | 5.7295 | 7.9546 | 0.9752 |
| Random Forest — Price change | 5.9624 | 7.6571 | 0.9770 |
| Original Linear Regression | 11.5591 | 15.2520 | 0.9088 |
| Tuned Ridge Regression | 11.5596 | 15.2523 | 0.9088 |
| Tuned Linear Regression | 11.5796 | 15.4139 | 0.9068 |
| Selected Random Forest | 39.2531 | 47.9874 | 0.0971 |
| Original Random Forest | 41.9471 | 50.9427 | -0.0175 |

## Key Findings

- The naïve baseline achieves the lowest test MAE of $4.4716.
- Price change Linear Regression achieves a similar test MAE of $4.4858.
- Combined feature selection and target reformulation reduce Linear Regression's test MAE by approximately 61.19% relative to the original model.
- The equivalent Random Forest improvement is approximately 85.79%.
- Random Forest's R² improves from -0.0175 to 0.9770 through feature selection and price change prediction.
- 145 of the 250 test targets exceed the maximum training target, limiting absolute-price Random Forest predictions.
- Predicting price changes allows reconstructed Random Forest forecasts to exceed the historical training price range.
- Greater model complexity does not necessarily improve forecasting accuracy.

The supplementary experiments were conducted after examining the original 2025 test results. Although their configurations are selected using training-only cross-validation, their final test results are exploratory and require further independent validation.

## Additional Analysis

The notebook also investigates:

- Adjusted versus unadjusted closing prices.
- Moving-average window lengths.
- RSI sensitivity.
- Centred versus trailing moving averages and data leakage.
- Correlation between technical indicators.
- Monthly forecasting errors.
- Signed prediction errors.
- Directional accuracy.
- Extreme forecasting errors.

## Business Implications

The results demonstrate the importance of benchmarking predictive models against simple alternatives before deployment.

Financial organisations should prioritise:

- Appropriate feature and target selection.
- Independent model validation.
- Cost-effective model development.
- Continuous performance monitoring.
- Transparent forecasting and human oversight.
- Employee readiness and responsible technology adoption.

These findings support the discussion of predictive modelling and organisational change management in Task B.

## Repository Structure

    cw2-msft-prediction_2054873/
    ├── CW2_TaskA_Phase1.ipynb
    ├── requirements.txt
    ├── README.md
    └── cw2_outputs/
        ├── requirements.txt
        ├── data/
        │   ├── MSFT_raw.csv
        │   ├── extraction_info.txt
        │   ├── MSFT_features.csv
        │   ├── MSFT_model_data.csv
        │   ├── split_summary.csv
        │   ├── linear_coefficients.csv
        │   ├── linear_tuning.csv
        │   ├── ridge_tuning.csv
        │   ├── linear_tuning_comparison.csv
        │   ├── linear_tuning_predictions.csv
        │   ├── rf_tuning.csv
        │   ├── model_comparison.csv
        │   ├── feature_experiments.csv
        │   ├── error_diagnostics.csv
        │   ├── monthly_mae.csv
        │   ├── test_predictions.csv
        │   ├── model_metadata.json
        │   ├── environment_freeze.txt
        │   ├── feature_combination_results.csv
        │   ├── expanded_rf_tuning.csv
        │   ├── expanded_rf_summary.csv
        │   ├── expanded_rf_comparison.csv
        │   ├── price_change_validation.csv
        │   ├── final_test_predictions.csv
        │   └── final_test_comparison.csv
        └── figures/
            └── Figures 1–24

The output archive contains 25 data and reproducibility files, 24 figures and one requirements file.

## Generated Figures

| Figure | Description |
|---|---|
| 1 | Five-year adjusted closing price |
| 2 | Rolling volatility |
| 3 | Drawdown analysis |
| 4 | Annual return and volatility |
| 5 | Daily return distribution |
| 6 | Technical indicators |
| 7 | MA20 versus EMA20 |
| 8 | Correlation analysis |
| 9 | Chronological training and testing split |
| 10 | Linear Regression and baseline predictions |
| 11 | Random Forest hyperparameter tuning |
| 12 | Random Forest predictions |
| 13 | Original model prediction comparison |
| 14 | Original model performance comparison |
| 15 | Controlled feature comparison |
| 16 | Monthly forecasting errors |
| 17 | Signed prediction errors |
| 18 | Linear and Ridge hyperparameter tuning |
| 19 | Supplementary tuned linear model predictions |
| 20 | Exhaustive feature combination comparison |
| 21 | Expanded Random Forest tuning comparison |
| 22 | Price change validation comparison |
| 23 | Final test performance comparison |
| 24 | Price change test predictions |

## Reproducibility

The notebook uses a frozen historical dataset, pinned direct package versions and a fixed random seed.

The exported model_metadata.json records:

- Random seed and package versions.
- Dataset extraction timestamp.
- Training and testing cutoff date and sample sizes.
- Original model settings.
- Linear and Ridge tuning configurations.
- Cross-validation settings.
- Feature combination experiment results.
- Expanded Random Forest tuning settings and results.
- Price change experiment settings and validation results.
- Final test evaluation results.
- Exploratory evaluation status.

The environment_freeze.txt file records the installed package environment.

## Dependencies

| Package | Version |
|---|---|
| Python | 3.13.18 |
| numpy | 2.4.6 |
| pandas | 2.2.3 |
| matplotlib | 3.10.0 |
| scikit-learn | 1.6.1 |
| yfinance | 0.2.66 |

Random seed: **42**

Python is the recorded execution version. Python itself and indirect dependencies are not strictly locked.

## How to Run

1. Open CW2_TaskA_Phase1.ipynb in Google Colab.
2. Select Runtime → Run all.
3. Allow the required packages to install.
4. Restart the runtime and run all cells again if requested by the version checks.
5. Confirm that the frozen dataset is loaded from the local data folder or GitHub.
6. Allow the original and supplementary experiments to complete.
7. Run the final export cell.
8. Download the automatically generated cw2_outputs.zip archive.

The expanded Random Forest search may require additional execution time.

## Limitations

- The analysis focuses on one company and one final test year.
- Historical indicators cannot anticipate all market events.
- Moving averages may lag sudden price changes.
- Absolute-price Random Forest models cannot extrapolate beyond their training target range.
- Highly correlated indicators may affect coefficient interpretation.
- Retrospectively adjusted prices limit strict point-in-time interpretation.
- Supplementary test results require independent validation.
- Forecasting accuracy does not establish trading profitability.
- Transaction costs and investment returns are not modelled.

The forecasts are intended for academic analysis and do not constitute investment advice.

## Data Source

Yahoo Finance — [Microsoft Historical Data](https://finance.yahoo.com/quote/MSFT/history/).

Accessed on 6 December 2026 through yfinance.
