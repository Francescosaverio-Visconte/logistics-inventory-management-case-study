# Inventory Model – Assumptions and Calculations

## Planning assumptions

| Parameter | Value | Rationale |
|---|---:|---|
| Target cycle service level | 95% | Illustrative service target |
| Z-score | 1.65 | Approximation for a 95% one-sided service factor |
| Days per year | 365 | Calendar-day conversion |
| Average days per month | 30.4 | Monthly-demand variability proxy |
| Replenishment coverage horizon | 30 days | Illustrative replenishment coverage |

## Calculations

- Annual demand = sum of the 12 monthly demand observations.
- Average daily demand = annual demand / 365.
- Daily demand standard deviation proxy = sample standard deviation of monthly demand / 30.4.
- Safety stock = round up [1.65 × daily-demand standard deviation proxy × square root of supplier lead time].
- Reorder point = round up [average daily demand × lead time + safety stock].
- Indicative order quantity = round up to a supplier pack multiple the amount required to cover 30 days of average demand plus safety stock, less current stock.

## Important limitations

The dataset contains monthly, not daily, demand. Dividing the standard deviation of monthly totals by 30.4 is a simplified proxy and does not provide a statistically exact estimate of daily demand variability. A production-grade model should use daily demand observations, check demand distribution assumptions, distinguish calendar days from working days, and validate supplier lead-time variability.

The suggested order quantity is an illustrative planning signal. It is not a purchase order and does not include budget constraints, storage capacity, shipment constraints or open purchase orders.

All values are synthetic and intended for portfolio demonstration only.