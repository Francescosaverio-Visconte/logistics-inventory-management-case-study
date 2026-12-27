# Demand Forecasting – Three-Month Moving Average

## Objective

Estimate the next month's demand for each SKU and test the method against the last three historical months. The method is deliberately kept at an intermediate level so the calculation can be explained and reproduced in Excel.

## Method selected

A simple moving average (SMA) using the three most recent actual months:

`Forecast(t) = (Actual(t-1) + Actual(t-2) + Actual(t-3)) / 3`

Each SKU is forecast independently. The forecast remains unrounded in the calculations; a rounded whole-unit value is provided for operational interpretation.

### Rolling backtest

The historical series is used in chronological order:
- October forecast = average of July, August and September actual demand.
- November forecast = average of August, September and October actual demand.
- December forecast = average of September, October and November actual demand.

This creates 30 SKU-month observations (10 SKUs × 3 test months). For every test month, only the three preceding actual months are used.

### Next-month forecast

The next January forecast is calculated as the average of October, November and December actual demand for each SKU. This is a forecast for the next January in the simulated timeline, not a claim about a real calendar year's demand.

## Accuracy metrics

- **MAE (Mean Absolute Error):** average absolute difference between forecast and actual, expressed in units per SKU-month.
- **MAPE (Mean Absolute Percentage Error):** average absolute percentage error across SKU-month observations.
- **WAPE (Weighted Absolute Percentage Error):** sum of absolute errors divided by total actual demand. This gives higher-volume SKUs more weight.
- **Forecast bias:** sum of forecast minus actual. A positive value indicates aggregate over-forecasting.

## Backtest results

| Metric | Result |
|---|---:|
| Test observations | 30 SKU-months |
| MAE | 32.58 units per SKU-month |
| MAPE | 23.76% |
| WAPE | 13.28% |
| Forecast bias | +501.97 units |

| Test month | Actual total | Forecast total | MAE | MAPE | WAPE |
|---|---:|---:|---:|---:|---:|
| Oct | 2494 | 2730.66 | 26.4 | 18.34% | 10.59% |
| Nov | 2444 | 2615.33 | 33.13 | 26.79% | 13.56% |
| Dec | 2420 | 2513.98 | 38.2 | 26.16% | 15.79% |

## Interpretation

The three-month moving average provides a transparent baseline, but the backtest shows material error. In particular, several seasonal products (such as Garden Hose, Outdoor Spotlight and Folding Garden Chair) have sharply declining demand after summer. A trailing moving average reacts slowly to such turning points and tends to over-forecast during the decline.

The overall MAPE is influenced by low-volume SKUs, while WAPE better reflects aggregate unit error relative to total demand. Both should be reported rather than relying on one metric alone.

## Limitations and next steps

1. Only twelve months of synthetic observations are available. This is too little history to establish robust seasonal patterns.
2. A three-month moving average smooths short-term variation but lags changes in trend and seasonality.
3. The exercise uses monthly total demand and assumes the previous three months are representative of the next month.
4. The model does not incorporate promotions, price changes, holidays, stockouts, one-off events or known customer orders.
5. The backtest covers only October–December. Results may not generalize to other periods.
6. Compare the SMA against a naïve forecast and a seasonal-naïve forecast before selecting an operational method.
7. For stronger validation, use more historical observations and rolling-origin backtesting across multiple forecast windows.

All data and results are synthetic and intended for portfolio demonstration only.
