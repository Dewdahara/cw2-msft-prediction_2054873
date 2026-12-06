# Microsoft Stock Price Forecasting

**University of Westminster | 6BUIS017W — CRM & CM with Business Intelligence**  
**Coursework 2:** Predictive Modelling and Change Management in Financial Technology  
**Student ID:** w2054873

## Project Overview

Task A investigates whether historical technical indicators can predict Microsoft's next-trading-day adjusted closing price. Linear Regression and Random Forest Regression are compared against a naïve baseline to assess whether model complexity provides practical forecasting value.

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
| Target | Next-trading-day adjusted closing price |

Non-trading days are not filled or inserted. Initial observations without sufficient indicator history and the final observation without a next-day target are excluded. The frozen dataset is retained to ensure reproducibility.

## Coursework Coverage

| Section | Implementation |
|---|---|
| A1 | Five-year price trend, volatility, drawdown, annual performance and return distribution |
| A2 | MA20, EMA20, MA50 and RSI14 calculations, validation and sample data |
| A3 | Chronological training and testing split with leakage prevention |
| A4 | Linear Regression using MA20 and MA50, with supplementary OLS and Ridge hyperparameter tuning |
| A5 | Actual versus predicted prices, MAE, RMSE, R², naïve baseline and tuned-model evaluation |
| A6 | Fitted intercept, coefficients and regression equation |
| A7 | Random Forest using four indicators, hyperparameter tuning and model comparison |

## Technical Indicators

| Indicator | Description |
|---|---|
| MA20 | 20-day Simple Moving Average |
| EMA20 | 20-day Exponential Moving Average |
| MA50 | 50-day Simple Moving Average |
| RSI14 | 14-day Relative Strength Index |

All indicators are calculated using current and historical observations without incorporating future prices.

## Training and Testing

| Dataset | Observations | Target period |
|---|---:|---|
| Training | 955 (79.25%) | March 2021–December 2024 |
| Testing | 250 (20.75%) | January–December 2025 |

The dataset is split chronologically using a target-date cutoff of 1 January 2025. Random splitting is avoided to preserve temporal order.

## Models

- Naïve baseline
- Ordinary Least Squares Linear Regression
- Hyperparameter-tuned Linear Regression
- Hyperparameter-tuned Ridge Regression
- Hyperparameter-tuned Random Forest Regression

The original Linear Regression uses MA20 and MA50. Random Forest uses MA20, EMA20, MA50 and RSI14.

## Hyperparameter Tuning

All tuning experiments use five-fold expanding-window TimeSeriesSplit cross-validation with a one-observation gap. Hyperparameters are selected using mean validation MAE without using the final test dataset.

### Linear Regression

| Hyperparameter | Values tested | Selected value |
|---|---|---|
| fit_intercept | True, False | False |

- Configurations tested: 2
- Validation fits: 10
- Best validation MAE: $10.9006

### Ridge Regression

| Hyperparameter | Values tested | Selected value |
|---|---|---|
| alpha | 0.001, 0.01, 0.1, 1, 10, 100, 1000 | 0.001 |

StandardScaler is incorporated into a pipeline to prevent preprocessing leakage during cross-validation.

- Configurations tested: 7
- Validation fits: 35
- Best validation MAE: $11.2489

### Random Forest Regression

| Hyperparameter | Values tested | Selected value |
|---|---|---|
| max_depth | 5, 10, None | 10 |
| min_samples_leaf | 1, 5, 10 | 5 |
| max_features | 1.0, sqrt | 1.0 |
| n_estimators | Fixed at 200 | 200 |
| random_state | Fixed at 42 | 42 |

- Configurations tested: 18
- Validation fits: 90
- Best validation MAE: $18.6421

### Tuning Summary

| Model | Configurations | Validation fits |
|---|---:|---:|
| Linear Regression | 2 | 10 |
| Ridge Regression | 7 | 35 |
| Random Forest | 18 | 90 |
| Total | 27 | 135 |

The total excludes final model refits and separate feature experiments.

## Final Test Performance

All five forecasting approaches are evaluated on the same 250 target dates in 2025.

| Model | MAE (USD) | RMSE (USD) | R² |
|---|---:|---:|---:|
| Naïve baseline | 4.4716 | 6.4727 | 0.9836 |
| Original Linear Regression | 11.5591 | 15.2520 | 0.9088 |
| Tuned Linear Regression | 11.5796 | 15.4139 | 0.9068 |
| Tuned Ridge Regression | 11.5596 | 15.2523 | 0.9088 |
| Tuned Random Forest | 41.9471 | 50.9427 | -0.0175 |

The naïve baseline outperforms all trained models. Linear Regression tuning improves validation MAE by approximately 3.10% but slightly worsens test performance. Ridge Regression produces nearly identical results to the original Linear Regression.

Random Forest struggles to extrapolate beyond its training target range, with 145 of the 250 test targets exceeding the maximum training target.

## Additional Experiments

The notebook includes supplementary investigations into:

- Adjusted versus unadjusted closing prices.
- Moving-average window lengths.
- RSI sensitivity.
- Centred versus trailing moving averages and data leakage.
- Two versus four explanatory variables.
- Linear and Ridge Regression hyperparameter tuning.
- Monthly forecasting errors.
- Signed prediction errors.
- Directional accuracy.
- Extreme forecasting errors.

These experiments provide further insight into feature selection, model behaviour and financial forecasting reliability.

## Business Implications

The findings demonstrate that greater model complexity and hyperparameter tuning do not necessarily improve financial forecasting performance.

Financial organisations should prioritise appropriate benchmarking, independent validation, feature selection, continuous model monitoring and human oversight before deploying predictive technologies for investment decisions.

## Repository Structure

```text
cw2-msft-prediction_2054873/
├── CW2_TaskA_Complete_Pinned.ipynb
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
    │   └── environment_freeze.txt
    └── figures/
        └── Main figures 1–19
```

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
| 15 | Feature selection experiments |
| 16 | Monthly forecasting errors |
| 17 | Signed prediction errors |
| 18 | Linear and Ridge hyperparameter tuning |
| 19 | Supplementary tuned linear model predictions |

## Reproducibility

The notebook uses a frozen historical dataset, pinned package versions and a fixed random seed.

The exported model_metadata.json records:

- Random seed.
- Python and package versions.
- Dataset extraction timestamp.
- Training and testing cutoff date.
- Training and testing sample sizes.
- Random Forest settings.
- Linear Regression hyperparameter grid and selected settings.
- Ridge Regression hyperparameter grid and selected settings.
- Cross-validation configuration.
- Selected linear model validation MAE.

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

1. Open the notebook in Google Colab.
2. Select Runtime → Run all.
3. Allow the required packages to install.
4. Restart the runtime and run all cells again if requested by the version checks.
5. Confirm that the frozen dataset is loaded from the local data folder or GitHub.
6. Allow the model training, hyperparameter tuning and additional experiments to complete.
7. Run the final export cell.
8. Download the automatically generated cw2_outputs.zip archive.

The archive contains the generated datasets, figures, model results and reproducibility records.

## Limitations

- The analysis focuses on a single company and one final test year.
- Historical technical indicators cannot anticipate all market events.
- Moving averages may lag sudden price changes.
- Random Forest cannot extrapolate beyond its historical training target range.
- Highly correlated indicators may affect coefficient interpretation.
- Retrospectively adjusted prices limit strict point-in-time interpretation.
- Forecasting accuracy does not establish trading profitability.
- Transaction costs and investment returns are not modelled.

The forecasts are intended for academic analysis and do not constitute investment advice.

## Data Source

Yahoo Finance — [Microsoft Historical Data](https://finance.yahoo.com/quote/MSFT/history/).

Accessed on 6 December 2026 through yfinance.
