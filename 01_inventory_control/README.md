# 01 — Inventory Control: ABC-XYZ Analysis

## Objective

Classify a catalog of 7,082 SKUs from an Amazon e-commerce dataset using ABC and XYZ analysis to identify high-value products, measure demand variability, and align inventory management policies by segment.

---

## Dataset

| Field | Detail |
|---|---|
| Source | Kaggle — [Amazon Sale Report](https://www.kaggle.com/datasets/thedevastator/unlock-profits-with-e-commerce-sales-data) |
| Author | thedevastator |
| Records | 107,160 shipped order lines (filtered from ~129,000 raw records) covering 7,082 SKUs |
| Period | 31 March 2022 – 29 June 2022 (April, May, and June are full months) |
| Columns Used | `SKU`, `Category`, `Size`, `Date`, `Qty`, `Amount` |

---

## Methodology

### Data Preparation
- Filtered to `Status = Shipped` to exclude cancelled and pending transactions.
- Standardized mixed date strings (`MM-DD-YY` and `MM-DD-YYYY`) into consistent Excel dates across 31 Mar – 29 Jun 2022.
- Converted `Amount` from text strings into numeric values and standardized apparel category labels.

### ABC Analysis (3-Month Sales Value)

| Class | Criterion | SKUs | % of SKUs |
|---|---|---|---|
| A | Top 80% of total sales value | 1,967 | 27.8% |
| B | Next 15% of total sales value | 2,143 | 30.3% |
| C | Bottom 5% of total sales value | 2,972 | 42.0% |

> Note: Because unit cost is unavailable in the source dataset, ABC classification is computed on 3-month revenue (`Amount`) across all 7,082 classified SKUs.

### XYZ Analysis (Monthly Demand Variability)

Demand variability is measured using the Coefficient of Variation (`CV = Std Dev / Mean` of monthly units sold across the three full months, April–June 2022, covering 7,081 SKUs with sales in that window):

| Class | Criterion | SKUs | % of SKUs |
|---|---|---|---|
| X | CV < 0.5 — stable demand | 1,528 | 21.6% |
| Y | 0.5 ≤ CV < 1.0 — variable demand | 2,583 | 36.5% |
| Z | CV ≥ 1.0 — erratic demand | 2,970 | 41.9% |

### Combined ABC × XYZ Matrix (SKU Counts)

| | X (Stable) | Y (Variable) | Z (Erratic) |
|---|---|---|---|
| **A** | 760 | 967 | 240 |
| **B** | 554 | 1,006 | 583 |
| **C** | 214 | 610 | 2,147 |

---

## File Structure

```text
01_inventory_control/
├── 01_inventory_control.xlsx
├── images/
│   ├── 01_abc_pareto.png
│   └── 02_abc_xyz_matrix.png
└── README.md
```

**Workbook Sheets:**

| Sheet | Description |
|---|---|
| `Summary` | Executive KPI summary, ABC/XYZ breakdowns, ABC × XYZ matrix, and key insights |
| `ABC Analysis` | SKU-level 3-month sales value, cumulative revenue %, and ABC class |
| `XYZ Analysis` | Monthly unit demand (Apr–Jun 2022), CV calculation, XYZ class, and paired ABC class |
| `Clean Data` | Filtered shipped transactions with standardized dates and numeric amounts |
| `Pivot Table` | Supporting SKU-by-month demand pivot feeding the XYZ calculations |

---

## Results Preview

![ABC Pareto Curve](images/01_abc_pareto.png)

![ABC-XYZ Matrix](images/02_abc_xyz_matrix.png)

---

## Key Findings

1. **Strong revenue concentration:** 27.8% of SKUs (Class A) represent 80% of total 3-month sales value.
2. **High-value SKUs are the most predictable:** 1,727 of the 1,967 Class A SKUs fall into X or Y, while only 240 are erratic (A–Z).
3. **Erratic demand clusters in the low-value tail:** C–Z is the dominant profile (2,147 SKUs), accounting for 72.3% of all Class Z items.
4. **Segment-specific stocking policy:** Apply forecast-driven replenishment and tight control to A–X (760 SKUs) and A–Y (967 SKUs); use periodic review for B–Y and C–Y; manage C–Z items via make-to-order or minimal buffer stock.

---

## Limitations

- **Revenue proxy:** Unit cost data is unavailable, so ABC reflects sales value rather than procurement cost.
- **No stock-on-hand fields:** Current inventory levels and lead times are outside this dataset (addressed in Module 02).
- **3-month horizon:** Three full monthly observations yield a coarse CV estimate; a 12-month history is recommended for production planning.

---

## Tools Used

- Microsoft Excel (Pivot Tables, `SUMIF`, `COUNTIF`, `COUNTIFS`, `VLOOKUP`, `TEXT`, `DATE`, Conditional Formatting)

## Author

**Amit Kumar Behera** · akbehera11@gmail.com · NIT Rourkela
