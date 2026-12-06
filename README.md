Microsoft Stock Price Forecasting
University of Westminster | 6BUIS017W — CRM & CM with Business Intelligence
Coursework 2: Predictive Modelling and Change Management in Financial Technology
Student ID: w2054873
Project overview
Task A investigates whether historical technical indicators can predict Microsoft's next-trading-day adjusted closing price. Linear Regression and Random Forest Regression are compared against a naïve baseline to assess whether model complexity provides practical forecasting value.
Dataset
Item	Description
Source	Yahoo Finance, accessed using yfinance
Ticker	MSFT
Extraction time	2026-12-06 02:06 UTC
Study period	1 January 2021–31 December 2025
Observed trading dates	4 January 2021–31 December 2025
Price field	Adjusted Close (USD)
Raw observations	1,255
Missing observations in recorded price fields	None
Corporate actions	20 dividend payments; no stock splits
Indicator-ready observations	1,206
Modelling observations	1,205
Target	Adjusted close on the next trading day


Non-trading days are not filled or inserted. Initial observations without sufficient indicator history and the final observation without a next-day target are excluded. The frozen dataset is retained to avoid changes caused by subsequent downloads.
Coursework coverage
Section	Implementation
A1	Five-year price trend, volatility, drawdown, annual performance and return distribution
A2	MA20, EMA20, MA50 and RSI14, calculation validation and sample data
A3	Chronological split by target date; training targets before 2025 and testing targets during 2025
A4	Linear Regression using MA20 and MA50
A5	Actual versus predicted prices, MAE, RMSE, R² and naïve baseline
A6	Fitted intercept, coefficients and regression equation
A7	Random Forest using MA20, EMA20, MA50 and RSI14; training-only tuning and test comparison


Experiments and evaluation
The notebook examines adjusted versus unadjusted prices, moving-average window lengths, RSI sensitivity and the leakage risk of centred moving averages. Additional experiments compare two versus four indicators across both algorithms using the same training folds. Monthly errors, signed errors, directional matches and extreme forecast errors provide further insight into practical reliability.

Random Forest uses 200 trees, seed 42 and a grid of 18 configurations covering maximum depth, minimum leaf size and maximum features. Five chronological validation folds with a one-observation gap are used to select settings by MAE. The final 2025 test period is not used for tuning. All primary models are evaluated on the same target dates.
Repository structure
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
    │   ├── rf_tuning.csv
    │   ├── model_comparison.csv
    │   ├── feature_experiments.csv
    │   ├── error_diagnostics.csv
    │   ├── monthly_mae.csv
    │   ├── test_predictions.csv
    │   ├── model_metadata.json
    │   └── environment_freeze.txt
    └── figures/                 # Main figures 1–17
The structure above describes the intended completed repository after running and uploading the exported evidence. Optional experiments also produce notebook outputs.
How to reproduce the analysis
1. Open CW2_TaskA_Complete_Pinned.ipynb in Google Colab using a fresh runtime.
2. Select Runtime → Run all. The first cell installs and checks the pinned packages. Internet access is required.
3. If the version check requests a restart, restart the runtime and run all cells again.
4. Confirm that the data-loading cell reports Loaded snapshot from GitHub. in a fresh session. If using an existing local snapshot, verify it matches the repository copy and extraction date.
5. Allow the Random Forest grid search and experiments to finish.
6. The final cell creates cw2_outputs.zip, containing the generated data, figures and reproducibility records. Extract it and upload its contents to the existing cw2_outputs/ folder if updating the repository.
For local execution, use a compatible Python environment (the original Phase 1 run recorded Python 3.13.18), install the dependencies with python -m pip install -r requirements.txt, and open the notebook in Jupyter. The notebook records the actual Python version and full installed package list. Python itself and transitive dependencies are not strictly locked, so exact cross-environment equivalence is not guaranteed.
Dependencies
Package	Version
numpy	2.4.6
pandas	2.2.3
matplotlib	3.10.0
scikit-learn	1.6.1
yfinance	0.2.66


Random seed: 42.
Limitations
Historical price indicators cannot anticipate all market events. Moving averages may lag sudden price changes, and Random Forest has limited ability to extrapolate beyond training target values. Adjusted prices reflect the historical adjustment convention of the saved snapshot, rather than a verified point-in-time data feed. The analysis evaluates forecasting errors, not trading profitability; transaction costs and investment returns are not modelled. The forecasts are for academic analysis, not investment advice.
Data source
Yahoo Finance — Microsoft historical data. Accessed 6 December 2026 through yfinance.
