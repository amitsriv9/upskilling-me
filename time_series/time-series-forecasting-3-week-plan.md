# 3-Week Plan: Time Series Forecasting for Software Engineers

**Assumptions:** you code comfortably in Python, have basic stats/ML familiarity, and can put in ~1.5-2 hours on weekdays and 3-4 hours on weekends (~15 hrs/week). Everything in the plan itself is free and hands-on.

**Core stack:** `pandas`, `statsmodels`, `scikit-learn`, `statsforecast` (fast classical models), `lightgbm`, and optionally `darts` or `neuralforecast` for deep learning.

**Primary reference:** *Forecasting: Principles and Practice* (Hyndman & Athanasopoulos, 3rd ed., free at https://otexts.com/fpp3). It's R-based, but the concepts transfer directly.

---

## Week 1: Foundations and Classical Methods

**Goal:** understand what makes time series different, and build strong baselines.

| Days | Topic | Do |
|---|---|---|
| 1 | Time series anatomy: trend, seasonality, cycles, noise; pandas datetime handling, resampling, rolling windows | Load a dataset (e.g. airline passengers, M5 or Store Sales from Kaggle) and plot decomposition with `statsmodels` STL |
| 2 | Stationarity, autocorrelation (ACF/PACF), differencing | Run ADF/KPSS tests; read ACF/PACF plots |
| 3 | **Baselines**: naive, seasonal naive, moving average, drift | Implement these by hand. They're the bar every fancier model must clear |
| 4 | Exponential smoothing (SES, Holt, Holt-Winters/ETS) | Fit with `statsmodels` or `statsforecast` |
| 5 | ARIMA/SARIMA intuition and `auto_arima` | Fit on your dataset; read residual diagnostics |
| Weekend | **Evaluation done right** | Learn MAE, RMSE, MAPE, sMAPE, MASE. Build **time-based train/test splits and rolling-origin cross-validation**. Never shuffle time series data |

**Checkpoint:** you can explain why random K-fold leaks future data, and you have a baseline vs. ETS vs. ARIMA comparison table with MASE.

- [ ] Day 1 done
- [ ] Day 2 done
- [ ] Day 3 done
- [ ] Day 4 done
- [ ] Day 5 done
- [ ] Weekend done
- [ ] Checkpoint reached

---

## Week 2: Machine Learning Approaches

**Goal:** frame forecasting as supervised learning, which is where most production systems live.

| Days | Topic | Do |
|---|---|---|
| 1 | Feature engineering: lags, rolling statistics, calendar features (day of week, holidays), Fourier terms | Build a feature pipeline, taking care to avoid leakage |
| 2 | Gradient boosting for forecasting | Train LightGBM on lag features; compare to Week 1 models |
| 3 | Forecasting strategies: recursive vs. direct vs. multi-output | Implement recursive and direct for a 14-step horizon |
| 4 | Exogenous variables (price, promotions, weather) | Add external regressors; measure the lift |
| 5 | Multiple series: global vs. local models | Train one LightGBM across many series (e.g. M5 subset) |
| Weekend | **Prophet and probabilistic forecasts** | Try Prophet for trend/holiday-heavy data; produce prediction intervals and quantile forecasts (LightGBM quantile objective, conformal prediction via `mapie` or `statsforecast`) |

**Checkpoint:** a LightGBM model that beats your best classical model on at least one dataset, with proper rolling-origin validation, and prediction intervals you've checked for calibration.

- [ ] Day 1 done
- [ ] Day 2 done
- [ ] Day 3 done
- [ ] Day 4 done
- [ ] Day 5 done
- [ ] Weekend done
- [ ] Checkpoint reached

---

## Week 3: Deep Learning, Foundation Models, and Production

**Goal:** know what's state of the art, when it's worth it, and how to ship.

| Days | Topic | Do |
|---|---|---|
| 1 | Deep learning overview: N-BEATS, N-HiTS, TFT, PatchTST, DeepAR | Run one through `neuralforecast` or `darts` on a benchmark |
| 2 | **Pretrained/foundation models**: Chronos, TimesFM, Moirai | Run zero-shot forecasts on your dataset and compare against your LightGBM and baselines |
| 3 | Anomaly detection and changepoints (briefly) | Try residual-based detection or `ruptures` |
| 4 | Production concerns: retraining cadence, drift monitoring, backtesting pipelines, hierarchical reconciliation (briefly) | Sketch an architecture: data → features → train → backtest → serve → monitor |
| 5-Weekend | **Capstone project** | Pick a real dataset (your own work data is ideal: traffic, API load, sales, cost). Deliver: EDA, baselines, 2-3 model families, rolling CV, intervals, and a short write-up with a model comparison |

**Checkpoint:** a reproducible repo with a README showing results, and the ability to defend your model choice.

- [ ] Day 1 done
- [ ] Day 2 done
- [ ] Day 3 done
- [ ] Day 4 done
- [ ] Day 5 and weekend capstone done
- [ ] Checkpoint reached

---

## Principles to Keep in Mind

1. **Baselines first.** Seasonal naive is embarrassingly hard to beat on many datasets. If your model can't beat it, something's wrong.
2. **Leakage is the #1 bug.** Check that every feature is available at forecast time.
3. **Match validation to deployment.** Use the same horizon and retraining cadence you'd use in production.
4. **Simple often wins.** ETS/ARIMA/LightGBM with good features frequently match deep models. Deep learning and foundation models earn their place on large, many-series datasets.
5. **Forecast distributions, not points.** Decisions usually depend on uncertainty.

---

## General Resources

- **Book:** FPP3 (free online)
- **Kaggle:** M5 Forecasting, Store Sales, and Web Traffic Time Series datasets
- **Library docs:** Nixtla (`statsforecast`, `neuralforecast`, `mlforecast`) has excellent tutorials
- **Papers/benchmarks:** the M4/M5 competition summaries are worth skimming for what actually works
- **Optional book:** *Modern Time Series Forecasting with Python* (Manu Joseph) for a code-first treatment

---

## Appendix: Week 1 Resources

> Listed from memory, so check availability and pricing before buying anything.

### Free

**Primary text**
- **FPP3** (https://otexts.com/fpp3): read Ch. 2 (graphics), Ch. 3 (decomposition), Ch. 5 (benchmarks, residual diagnostics, evaluation, time series cross-validation), Ch. 8 (exponential smoothing), Ch. 9 (ARIMA). Code is R, so use it for concepts and implement in Python.

**Hands-on in Python**
- **Kaggle Learn: Time Series**: short, notebook-based; a good Day 1 warm-up.
- **statsmodels docs and example notebooks**: STL, ETS/Holt-Winters, ACF/PACF, ADF/KPSS, SARIMAX.
- **Nixtla `statsforecast` docs and tutorials**: fast ETS/ARIMA/baselines and cross-validation, reused in later weeks.

**Alternative explanations**
- **Penn State STAT 510 (Applied Time Series Analysis)**: free lessons, more mathematical on ACF/PACF and ARIMA.
- **Robert Nau's Duke notes on ARIMA**: clear, practical walkthrough of ARIMA identification.
- **Rob Hyndman's blog and YouTube talks**: useful when a topic doesn't click in the book.

### Paid

**Books**
- *Time Series Forecasting in Python* (Marco Peixeiro, Manning): code-first with statsmodels; baselines, ARIMA/SARIMA, evaluation.
- *Practical Time Series Analysis* (Aileen Nielsen, O'Reilly): broader and engineering-oriented, good on data handling and pitfalls.
- *Modern Time Series Forecasting with Python* (Manu Joseph, Packt): more useful for Weeks 2-3.

**Video courses**
- **Udemy: "Time Series Analysis, Forecasting, and Machine Learning"** (Lazy Programmer): Python-based, classical and ML methods. Wait for a sale.
- **Coursera: "Practical Time Series Analysis"** (SUNY): more statistics-heavy; can often be audited for free.
- **DataCamp** time series and forecasting tracks: interactive but fairly shallow.

### Lean Week 1 Schedule (no paid resources needed)

| Days | Use |
|---|---|
| 1 | Kaggle Learn + FPP3 Ch. 2-3 |
| 2 | FPP3 Ch. 9.1-9.5 (stationarity, differencing, ACF/PACF) + Penn State STAT 510 |
| 3 | FPP3 Ch. 5 (benchmarks) |
| 4 | FPP3 Ch. 8 + statsmodels ETS examples |
| 5 | FPP3 Ch. 9 + Nau's ARIMA notes + `statsforecast` AutoARIMA |
| Weekend | FPP3 Ch. 5.8-5.10 (cross-validation, accuracy metrics) + `statsforecast` cross-validation |
