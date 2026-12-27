# ABC Inventory Classification

## Purpose

ABC analysis prioritizes inventory control effort by ranking items according to their annual consumption value. It is based on the Pareto principle: a relatively small share of items often accounts for a large share of total inventory value. The exact distribution is data-dependent; the 80/15/5 thresholds below are a chosen classification convention, not a universal law.

## Calculation

For each SKU:

`Annual Consumption Value = Annual Demand × Unit Cost`

Then:
1. Rank SKUs from highest to lowest annual consumption value.
2. Calculate each SKU's percentage of total annual consumption value.
3. Calculate the cumulative percentage down the ranked list.
4. Assign classes using the project's thresholds:
   - A: cumulative share up to 80%.
   - B: cumulative share above 80% and up to 95%.
   - C: cumulative share above 95%.

The class is assigned using the cumulative percentage after adding the SKU. A SKU that takes the cumulative value over a threshold is assigned to the next band under this explicit rule.

## Results

Total annual consumption value: **€458,746.10** (synthetic).

| Class | Number of SKUs | Annual consumption value | Share of total value |
|---|---:|---:|---:|
| A | 7 | €363,319.30 | 79.20% |
| B | 2 | €66,408.80 | 14.48% |
| C | 1 | €29,018.00 | 6.33% |

## Interpretation

- **A items** receive the closest monitoring, frequent inventory reviews and careful replenishment control because they account for most of the modeled annual consumption value.
- **B items** receive periodic review and standard replenishment controls.
- **C items** can often be managed with simpler controls, while still considering service requirements, supplier constraints and operational criticality.

The ABC class is not a direct measure of stockout risk, profitability, product criticality or physical inventory value on hand. Those dimensions should be considered separately. For example, a low-value C item may still be essential to operations.

## Limitations

All products, demand figures and unit costs are synthetic. Annual demand is calculated from the twelve monthly demand observations in the simulation. The analysis assumes the unit cost is constant over the year and does not include holding costs, expiry, obsolescence, storage constraints or supplier minimum order values.

This is an educational portfolio exercise, not an actual procurement instruction.
