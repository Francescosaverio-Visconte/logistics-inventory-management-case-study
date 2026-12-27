# Initial Inventory Review

## Executive summary

The first version of the model contains ten fictional SKUs, twelve months of synthetic demand and five fictional suppliers.

| Indicator | Initial result |
|---|---:|
| SKUs reviewed | 10 |
| Annual demand | 30,231 units |
| Units currently on hand | 1,265 units |
| Inventory value at unit cost | €20,278 |
| SKUs at or below reorder point | 6 |
| Indicative replenishment quantity | 1,200 units |

## Initial replenishment signals

| SKU | Product | Current stock | Reorder point | Suggested order |
|---|---|---:|---:|---:|
| SKU-001 | LED Desk Lamp | 140 | 160 | 264 |
| SKU-002 | Plastic Storage Box | 250 | 317 | 300 |
| SKU-004 | Garden Hose 20m | 90 | 115 | 72 |
| SKU-005 | Stainless Steel Bottle | 210 | 241 | 264 |
| SKU-007 | LED Outdoor Spotlight | 60 | 75 | 180 |
| SKU-009 | Electric Kettle 1.7L | 80 | 98 | 120 |

The other four SKUs are above their calculated reorder points in this model version.

## Supplier scorecard (illustrative)

The weighted score uses on-time delivery (30%), quality (25%), price (20%), responsiveness (15%) and lead-time score (10%). Higher scores are better.

| Supplier | Weighted score |
|---|---:|
| SUP-01 | 92.70 |
| SUP-03 | 92.33 |
| SUP-05 | 92.23 |
| SUP-02 | 89.90 |
| SUP-04 | 88.45 |

## Interpretation

These are initial planning signals, not measured business outcomes. A SKU at or below reorder point should be reviewed against open purchase orders, stock allocated to orders, supplier calendars, minimum order quantities, storage constraints and current demand before any replenishment decision is made.

The suggested order quantity targets approximately 30 days of average demand plus safety stock, less current stock, rounded to a full supplier pack multiple.

## Limitations

Monthly totals are used to estimate a daily demand variability proxy. This is a simplified intermediate-level exercise, not a statistically complete service-level model. Daily demand and lead-time history would be required for a stronger operational estimate.

All data is synthetic and created for this portfolio simulation.
