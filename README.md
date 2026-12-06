# 6BUIS017W CRM & CM with Business Intelligence – Coursework 2

University of Westminster | Individual coursework: Predictive Modelling and Change Management in Financial Technology

**Student ID:** 20231474
**UOW:** w2054873

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Dewdahara/cw2-msft-prediction_2054873/blob/main/CW2_TaskA_Phase1.ipynb)

## What this repository contains

Task A: Python predictive modelling of Microsoft (MSFT) daily stock prices.

| Status | Part | Content |
|---|---|---|
| Done | Data statement | Source, extraction date, date range, price field, handling of corporate actions, missing observations and non-trading days |
| Done | A1 | Data visualisation (price chart, rolling volatility, drawdown, yearly return and volatility, return distribution) |
| Done | A2 | MA20, EMA20, MA50, RSI14 with validation, warm-up handling and sample dataset |
| Done | Target | Next trading day's adjusted close, built from information available on the prediction date |
| To be added | A3 to A7 | Train/test split, linear regression, evaluation, regression equation, random forest comparison |

## Repository structure

| Path | Content |
|---|---|
| `CW2_TaskA_Phase1.ipynb` | Main notebook (Colab). Cells 1-17 are the main work; Cells 18-21 are optional experiments |
| `cw2_outputs/data/MSFT_raw.csv` | Saved snapshot of the downloaded Yahoo Finance data (all columns) |
| `cw2_outputs/data/extraction_info.txt` | Time the snapshot was downloaded |
| `cw2_outputs/data/MSFT_features.csv` | Adjusted close with MA20, EMA20, MA50 and RSI14 (initial rows without enough history removed) |
| `cw2_outputs/data/MSFT_model_data.csv` | Features plus the next-trading-day target, used for modelling |
| `cw2_outputs/figures/` | Figures 1-8 produced by the notebook (PNG) |

## How to run

1. Click the **Open In Colab** badge above (or open `CW2_TaskA_Phase1.ipynb` in Google Colab).
2. Choose **Runtime → Run all**.
3. Cell 1 installs `yfinance` and prints the package versions. This needs internet access.
4. Cell 2 loads the saved snapshot from this repository, so no new download from Yahoo Finance happens, and the results stay the same. It should print `Loaded snapshot from GitHub.`

The notebook reads the snapshot through `GITHUB_BASE_URL` in Cell 2, which points to the `cw2_outputs/` folder of this repository. Do not delete or re-download the data files: the report depends on this one snapshot.

## Data description

| Item | Value |
|---|---|
| Source | Yahoo Finance via the `yfinance` Python package |
| Ticker | MSFT |
| Extraction time | 2026-12-06 02:06 UTC |
| Requested range | 2021-01-01 to 2025-12-31 (five complete calendar years) |
| Actual range | 2021-01-04 to 2025-12-31 (first and last trading days) |
| Price field | Adj Close (adjusted for dividends and splits) |
| Rows | 1,255 downloaded, 1,255 after cleaning |
| Corporate actions in period | 20 dividend payments, 0 stock splits |
| Missing values | None |
| Non-trading days | Not inserted or filled; the data contains trading days only |
| Features | MA20, EMA20, MA50, RSI14 |
| Rows after removing indicator warm-up | 1,206 (first date 2021-03-16) |
| Target | Adjusted close on the next trading day |
| Rows used for modelling | 1,205 (2021-03-16 to 2025-12-30) |

## Software versions and seed

| Item | Version |
|---|---|
| Python | 3.13.18 |
| pandas | 2.2.3 |
| numpy | 2.4.6 |
| matplotlib | 3.10.0 |
| scikit-learn | 1.6.1 |
| yfinance | 0.2.66 |
| Random seed | 42 |

The seed is set in Cell 1. It is not used in Phase 1 because nothing random happens yet.
