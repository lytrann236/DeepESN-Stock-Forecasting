# DeepESN Stock Price Forecasting for Vietnamese Stocks

Forecasting daily closing prices of 10 Vietnamese stocks with a multi-layer **Deep Echo State Network (DeepESN)**, benchmarked against ARIMA, a standard ESN, LSTM and Random Forest.

**Key results**

- DeepESN had the **lowest MAE on 9 of 10 stocks** and the lowest RMSE on all 10.
- Compared with a standard single-layer ESN, it reduced test MAE by **6–31%**.
- It trains in about **0.1 s per stock**, compared with about 28 s for LSTM.

![Model comparison](figures/model_comparison_mae.png)

---

## Highlights

- Multi-reservoir DeepESN with ReLU activation, bias term, Gaussian noise injection and a warm-up state.
- Hyperparameters tuned by grid search on a validation set: 1,200 combinations for DeepESN.
- Every stochastic model is evaluated over 6 random seeds and reported as mean ± std.
- Further analyses:
  - Ablation on reservoir depth.
  - Sensitivity to the smoothing window.
  - Permutation feature importance on input lags.
  - ADF stationarity tests.

## Data

Daily OHLC prices for 10 Vietnamese listed stocks, covering 2021–2026. Some series start in 2022.

| Ticker | Company | Ticker | Company |
| --- | --- | --- | --- |
| TCB | Techcombank | MSN | Masan Group |
| CTG | VietinBank | TPB | TPBank |
| CTS | VietinBank Securities | DBC | Dabaco |
| FPT | FPT Corporation | SAB | Sabeco |
| PAN | PAN Group | DIG | DIC Corp |

## Method

1. **Preprocessing.**
   - Apply a 5-day moving average to `Close`, then first-order differencing. The ADF test confirms the differenced series is stationary for all 10 stocks.
   - Scale with Min-Max, fitted on the training set only.
2. **Split.** The data is split chronologically: 80% train, 10% validation and 10% test (about 100 trading days).
3. **Models.**
   - DeepESN: 2–3 stacked sparse reservoirs with a ridge-regression readout.
   - Baselines: standard ESN, LSTM, Random Forest on a 10-day lag window, and ARIMA(p,1,q).
4. **Tuning.** Each model is grid-searched on validation MAE, then refit on train + validation.
5. **Metrics.** MAE, RMSE and MAPE are computed on the test set in price units (VND).

## Results

Test-set results, mean over 6 seeds. Full tables with standard deviations are in the notebook.

| Stock | DeepESN MAE | DeepESN MAPE | Best baseline (MAE) |
| --- | ---: | ---: | --- |
| TCB | 171 | 0.70% | Standard ESN (212) |
| CTG | 276 | 1.05% | Standard ESN (300) |
| CTS | 1,337 | 3.81% | **Random Forest (1,320)** |
| FPT | 3,200 | 4.29% | Standard ESN (4,240) |
| PAN | 343 | 1.46% | Random Forest (444) |
| DIG | 271 | 2.02% | Random Forest (371) |
| MSN | 815 | 1.10% | Standard ESN (890) |
| TPB | 336 | 2.08% | Standard ESN (376) |
| DBC | 959 | 4.97% | Standard ESN (1,150) |
| SAB | 455 | 0.99% | Standard ESN (546) |

| Average training time per stock | ESN | DeepESN | ARIMA | Random Forest | LSTM |
| --- | ---: | ---: | ---: | ---: | ---: |
| Seconds | 0.03 | 0.10 | 0.69 | 0.96 | 28.39 |

Example forecast for TPB on the test period:

![TPB forecast](figures/tpb_deepesn_forecast.png)

## Ablation: does depth help?

A deeper reservoir beat the single-layer version on every stock. The best depth varies: 3 layers was best for 7 of 10 stocks, and 2 layers for CTS, FPT and SAB.

![Ablation](figures/ablation_layers.png)

## Limitations and next steps

- **Smoothed target.** Errors are measured against the 5-day smoothed close, not the raw close. The sensitivity analysis shows that error falls as the window grows, so the reported MAPE is easier than forecasting raw prices. Next step: evaluate on the raw `Close`.
- **No naive baseline.** The study does not yet include a persistence model ("tomorrow = today"). This is the standard sanity check for price forecasting.
- **Single split.** Results come from one train/validation/test split of about 100 test days. Walk-forward validation would give a more robust estimate.
- **Different forecast setups.** ARIMA forecasts the whole test window in one multi-step run, while the ML models use observed lags at each step. A rolling one-step ARIMA would be a fairer comparison.

## Project structure

```text
.
├── data/                         # Raw daily price files (.xlsx / .csv), one per stock
├── figures/                      # Figures used in this README
├── notebooks/
│   └── DeepESN_Forecasting.ipynb # Full pipeline, results and analyses
├── requirements.txt
└── README.md
```

## How to run

```bash
git clone https://github.com/lytrann236/DeepESN-Stock-Forecasting.git
cd DeepESN-Stock-Forecasting
pip install -r requirements.txt
jupyter notebook notebooks/DeepESN_Forecasting.ipynb
```

Run all cells from top to bottom. Running the full grid search with LSTM on all 10 stocks takes a while on CPU.

## Author

**Trần Thị Lý** — Mathematics & Informatics, Hanoi University of Science and Technology
naratran2406@gmail.com
