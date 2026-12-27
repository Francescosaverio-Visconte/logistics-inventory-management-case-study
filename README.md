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

## 5. Methods

- Inventory position and reorder-point review
- Safety stock calculation
- Pack-size-aware replenishment quantity
- Weighted supplier scorecard
- Monthly demand profile and KPI monitoring

**Completed next analysis:** ABC inventory classification based on annual consumption value. The simulation classifies 7 SKUs as A (79.20% of value), 2 as B (14.48%) and 1 as C (6.33%).

**Planned next analyses:** moving-average demand forecasting, forecast-error assessment and inventory-turnover analysis.

## 6. Simulation Disclaimer

This is an independently developed fictional business simulation. All companies, suppliers, products, stock levels, unit costs, lead times, performance scores and demand figures are synthetic and created exclusively for educational and portfolio purposes. No confidential employer or client data is used.

---

**Author:** Francesco Saverio Visconte  
**Focus:** Supply Chain Management | Logistics | Operations
