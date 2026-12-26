# Stock Price Prediction

Predicting Apple's (AAPL) next-day closing price with machine learning, using daily price data and technical indicators from 2014–2023.

## What's here

- `Apple_Stock_Pred.ipynb` — the analysis notebook: feature engineering, a time-based train/test split (train 2018–2022, test 2023), and four regression models (Linear, Ridge, Lasso, ElasticNet) compared against a naive baseline.
- `aapl_2014_2023.csv` — daily AAPL data (2,516 rows, 2014-01-02 to 2023-12-29) with technical indicators (RSI, CCI, SMA/EMA, MACD, Bollinger, ATR).
- `Stock-Price-Prediction-with-Machine-Learning.pptx` — presentation of the project.

## Approach

- Target: next day's closing price (`close.shift(-1)`).
- Features: OHLCV plus technical indicators and RSI overbought/oversold flags.
- Split by year (no shuffling — this is time series data).
- Features scaled with `MinMaxScaler` fit on the training set only, to avoid leaking test-period information.
- Every model is compared with a naive baseline that predicts tomorrow's close equals today's close.

## Results (test year 2023)

| Model | R² | MSE | MAE |
|---|---|---|---|
| Naive baseline (tomorrow = today) | 0.98 | 4.56 | 1.65 |
| Linear Regression | 0.98 | 4.92 | 1.70 |
| Ridge Regression | 0.98 | 5.23 | 1.79 |
| Lasso Regression | 0.97 | 8.19 | 2.31 |
| ElasticNet Regression | 0.98 | 7.05 | 2.11 |

**Key takeaway:** the high R² values are misleading — stock prices move slowly day to day, so even the naive baseline scores R² ≈ 0.98, and none of the four models beat it on MAE/MSE. Predicting the *direction* or *return* instead of the raw price, and adding richer features, are natural next steps.

## How to run

```bash
pip install -r requirements.txt
jupyter notebook Apple_Stock_Pred.ipynb
```

Then run all cells top to bottom.
