# Demand Forecasting – Results Summary

## Next January forecast

The three-month moving average estimates total demand at **2452.66 units** for the next January in the simulated timeline (approximately 2453 units when expressed as whole units).

| SKU | Product | Oct | Nov | Dec | January forecast |
|---|---|---:|---:|---:|---:|
| SKU-001 | LED Desk Lamp | 395 | 418 | 448 | 420.33 |
| SKU-002 | Plastic Storage Box | 520 | 510 | 468 | 499.33 |
| SKU-003 | Cordless Drill 18V | 125 | 122 | 115 | 120.67 |
| SKU-004 | Garden Hose 20m | 132 | 101 | 85 | 106 |
| SKU-005 | Stainless Steel Bottle | 478 | 506 | 552 | 512 |
| SKU-006 | Wall Shelf 60cm | 110 | 108 | 102 | 106.67 |
| SKU-007 | LED Outdoor Spotlight | 198 | 154 | 132 | 161.33 |
| SKU-008 | Tool Organizer | 260 | 255 | 244 | 253 |
| SKU-009 | Electric Kettle 1.7L | 200 | 218 | 231 | 216.33 |
| SKU-010 | Folding Garden Chair | 76 | 52 | 43 | 57 |

## Backtest performance

The model was tested on October, November and December, forecasting each month using only the preceding three actual months.

| Metric | Result |
|---|---:|
| MAE | 32.58 units per SKU-month |
| MAPE | 23.76% |
| WAPE | 13.28% |
| Aggregate forecast bias | +501.97 units |

The positive bias indicates that the forecasts exceeded actual demand by 502 units in aggregate across the 30 SKU-month test observations.

## Operational interpretation

The SMA is a transparent baseline, not yet a recommended production forecasting model. It over-forecasts several seasonal products during the post-summer demand decline. Further testing against naïve and seasonal-naïve benchmarks is required before making operational decisions.

See `demand-forecasting-methodology.md` for assumptions, metric definitions and limitations.
