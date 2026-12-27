# Logistics & Inventory Management

### Supply Chain Management – Practical Case Study

**Industry:** Logistics & Distribution  
**Project Type:** Fictional business simulation  
**Level:** Intermediate  
**Tools:** Microsoft Excel, CSV datasets

## 1. Business Scenario

This project simulates a European distribution centre responsible for managing inventory and supplying retail customers. The scenario focuses on inventory levels, stock availability, supplier lead times and procurement efficiency.

The objective is to analyze inventory planning processes and develop transparent, data-driven replenishment recommendations.

## 2. Project Objectives

- Review stock positions against calculated reorder points.
- Estimate safety stock and replenishment quantities.
- Analyze twelve months of synthetic demand.
- Evaluate fictional suppliers using a weighted scorecard.
- Identify inventory risks and operational priorities.
- Prepare the foundation for demand forecasting and KPI reporting.

## 3. Simulation Scope

- 1 fictional distribution centre.
- 10 Stock Keeping Units (SKUs).
- 5 fictional suppliers.
- 12 months of synthetic demand history.
- Inventory management and replenishment planning.

## 4. Repository Contents

| Folder / File | Purpose |
|---|---|
| `01-business-case/project-overview.md` | Scenario, scope and analysis questions |
| `02-dataset/demand-history.csv` | Synthetic monthly demand by SKU |
| `02-dataset/inventory-master.csv` | Product, stock, cost and lead-time inputs |
| `02-dataset/supplier-data.csv` | Fictional supplier performance inputs |
| `03-analysis/model-assumptions.md` | Model logic, assumptions and limitations |
| `03-analysis/replenishment-review.csv` | SKU-level safety stock, reorder point and order signals |
| `03-analysis/initial-inventory-review.md` | Initial inventory findings and interpretation |
| `04-supplier-management/supplier-scorecard.csv` | Weighted fictional supplier evaluation |
| `05-abc-analysis/abc-analysis.csv` | Ranked SKUs by annual consumption value and ABC class |
| `05-abc-analysis/abc-analysis-methodology.md` | ABC calculation rules, thresholds and interpretation |
| `06-demand-forecasting/moving-average-backtest.csv` | 30 SKU-month forecasts and actuals for October–December |
| `06-demand-forecasting/next-month-forecast.csv` | Next-January forecast by SKU using the latest three months |
| `06-demand-forecasting/backtest-monthly-summary.csv` | Monthly forecast accuracy metrics |
| `06-demand-forecasting/demand-forecasting-methodology.md` | Three-month moving average method, validation and limitations |
| `06-demand-forecasting/results-summary.md` | Forecast outputs and interpretation |

## 5. Methods

- Inventory position and reorder-point review
- Safety stock calculation
- Pack-size-aware replenishment quantity
- Weighted supplier scorecard
- Monthly demand profile and KPI monitoring

**Completed next analysis:** ABC inventory classification based on annual consumption value. The simulation classifies 7 SKUs as A (79.20% of value), 2 as B (14.48%) and 1 as C (6.33%).

**Completed next analysis:** a three-month moving-average forecast by SKU, with a rolling October–December backtest. The backtest reports MAE of 32.58 units per SKU-month, MAPE of 23.76% and WAPE of 13.28%. The next-January forecast totals approximately 2,453 units. The results show forecast lag on several seasonal products, so this is a baseline method rather than a production-ready recommendation.

**Planned next analyses:** compare the moving average with naïve and seasonal-naïve benchmarks, then develop inventory-turnover analysis and an expanded KPI dashboard.

## 6. Simulation Disclaimer

This is an independently developed fictional business simulation. All companies, suppliers, products, stock levels, unit costs, lead times, performance scores and demand figures are synthetic and created exclusively for educational and portfolio purposes. No confidential employer or client data is used.

---

**Author:** Francesco Saverio Visconte  
**Focus:** Supply Chain Management | Logistics | Operations
