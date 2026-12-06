# Microsoft Stock Price Forecasting

**University of Westminster**  
**Module:** 6BUIS017W – CRM & CM with Business Intelligence  
**Coursework 2:** Predictive Modelling and Change Management in Financial Technology  
**Student ID:** w2054873

---

## 1. Project Overview

This project investigates whether historical technical indicators can predict Microsoft's (MSFT) next-trading-day adjusted closing price.

Linear Regression and Random Forest Regression are compared against a naïve baseline to determine whether additional model complexity provides meaningful forecasting value.

## 2. Dataset

| Item | Description |
|---|---|
| Data source | Yahoo Finance via yfinance |
| Stock ticker | MSFT |
| Extraction date | 6 December 2026, 02:06 UTC |
| Study period | 1 January 2021 – 31 December 2025 |
| Actual trading dates | 4 January 2021 – 31 December 2025 |
| Price field | Adjusted Close (USD) |
| Raw observations | 1,255 |
| Missing observations | None in recorded price fields |
| Corporate actions | 20 dividend payments and no stock splits |
| Indicator-ready observations | 1,206 |
| Modelling observations | 1,205 |
| Prediction target | Next trading day's adjusted closing price |

The original dataset is stored as a frozen snapshot to ensure reproducibility. Non-trading days are not artificially inserted or filled.

Initial observations without sufficient indicator history and the final observation without a next-day target are excluded.

## 3. Coursework Coverage

| Section | Implementation | Marks |
|---|---|---:|
| A1 | Historical price visualisation and risk analysis | 7 |
| A2 | Technical indicator calculation and validation | 15 |
| A3 | Chronological training and testing split | 10 |
| A4 | Linear Regression model | 10 |
| A5 | Prediction, evaluation and baseline comparison | 10 |
| A6 | Regression equation and coefficient interpretation | 8 |
| A7 | Random Forest training, tuning and comparison | 15 |
| **Total** | | **75** |

## 4. Technical Indicators

| Indicator | Description |
|---|---|
| MA20 | 20-day simple moving average |
| EMA20 | 20-day exponential moving average |
| MA50 | 50-day simple moving average |
| RSI14 | 14-day relative strength index |

All indicators are calculated using information available on or before the prediction date.

## 5. Predictive Models

### Naïve Baseline

Predicts that the next trading day's price will equal the current trading day's price.

### Linear Regression

Uses MA20 and MA50 to estimate the next trading day's adjusted closing price.

### Random Forest Regression

Uses MA20, EMA20, MA50 and RSI14 to capture potential non-linear relationships between historical indicators and future prices.

The Random Forest configuration includes:

- 200 decision trees
- Random seed of 42
- 18 hyperparameter configurations
- Five-fold time-series cross-validation
- One-observation validation gap
- Hyperparameter selection based on MAE
- Training-only hyperparameter tuning

## 6. Training and Testing Strategy

- Training period: target dates before 2025.
- Testing period: target dates during 2025.
- Chronological splitting rather than random shuffling.
- Identical final test dates across the primary models.
- No use of the final test period for hyperparameter tuning.

## 7. Evaluation Metrics

| Metric | Purpose |
|---|---|
| MAE | Measures the average absolute prediction error |
| RMSE | Places greater emphasis on large prediction errors |
| R² | Measures performance relative to a constant-mean benchmark |
| Directional accuracy | Measures how often the predicted price direction is correct |

MAE, RMSE and R² are the primary coursework evaluation metrics. Directional accuracy provides additional business insight.

## 8. Additional Experiments

The notebook includes experiments investigating:

- Closing price versus adjusted closing price.
- Different moving average window lengths.
- Different RSI window lengths.
- Data leakage caused by centred moving averages.
- Two-indicator versus four-indicator model performance.
- Linear Regression versus Random Forest using comparable feature sets.
- Random Forest hyperparameter sensitivity.
- Monthly forecasting errors.
- Signed prediction errors.
- Directional accuracy and extreme forecasting errors.

These experiments help assess whether additional indicators and model complexity provide practical forecasting benefits.

## 9. Repository Structure

```text
cw2-msft-prediction_2054873/
│
├── CW2_TaskA_Complete_Pinned.ipynb
├── requirements.txt
├── README.md
│
└── cw2_outputs/
    ├── requirements.txt
    │
    ├── data/
    │   ├── MSFT_raw.csv
    │   ├── extraction_info.txt
    │   ├── MSFT_features.csv
    │   ├── MSFT_model_data.csv
    │   ├── split_summary.csv
    │   ├── linear_coefficients.csv
    │   ├── rf_tuning.csv
    │   ├── model_comparison.csv
    │   ├── feature_experiments.csv
    │   ├── error_diagnostics.csv
    │   ├── monthly_mae.csv
    │   ├── test_predictions.csv
    │   ├── model_metadata.json
    │   └── environment_freeze.txt
    │
    └── figures/
        └── Figures 1–17 (.png)
```

The structure represents the intended completed repository after executing the notebook and uploading the generated outputs.

## 10. Software Requirements

| Package | Version |
|---|---|
| NumPy | 2.4.6 |
| pandas | 2.2.3 |
| Matplotlib | 3.10.0 |
| scikit-learn | 1.6.1 |
| yfinance | 0.2.66 |

**Random seed:** 42

Package versions are pinned in `requirements.txt`. The notebook also records the Python runtime and installed dependencies.

## 11. How to Run

### Option 1: Google Colab

1. Open the notebook in Google Colab.
2. Start a fresh runtime.
3. Select Runtime → Run all.
4. Allow dependency installation and model training to finish.
5. Review the generated results and visualisations.
6. Download the generated output archive.

### Option 2: Local Environment

Clone the repository:

```bash
git clone https://github.com/Dewdahara/cw2-msft-prediction_2054873.git
cd cw2-msft-prediction_2054873
```

Install the required packages in a compatible Python environment:

```bash
pip install -r requirements.txt
```

Open and execute the notebook using Jupyter or another compatible notebook environment.

## 12. Reproducibility

The following measures support reproducibility:

- Frozen historical dataset.
- Recorded data extraction timestamp.
- Fixed random seed.
- Pinned primary package versions.
- Recorded environment dependencies.
- Chronological training and testing periods.
- Training-only hyperparameter tuning.
- Saved model predictions and evaluation metrics.
- Exported figures and model metadata.

The notebook loads the original dataset snapshot from GitHub rather than downloading updated market prices.

## 13. Limitations

- Historical stock prices do not guarantee future performance.
- Technical indicators may react slowly to sudden market changes.
- Random Forest has limited ability to extrapolate beyond historical training prices.
- External economic and company-specific information is not included.
- Retrospectively adjusted prices may differ from information available in real time.
- Forecasting accuracy does not necessarily translate into profitable trading decisions.
- Transaction costs and trading profitability are not evaluated.

The models are intended for educational analysis and financial decision-support research rather than automated investment decisions.

## 14. Data Source

- [Yahoo Finance – Microsoft Historical Data](https://finance.yahoo.com/quote/MSFT/history/)
- [yfinance Documentation](https://ranaroussi.github.io/yfinance/)

---

*Developed for academic purposes as part of the University of Westminster 6BUIS017W Coursework 2 assessment.*
