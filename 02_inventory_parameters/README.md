# 02 — Inventory Parameters: Safety Stock, EOQ & Replenishment Analysis

## Objective

Calculate quantitative replenishment parameters for a 290-SKU catalog using 25 months of order history to determine safety stock levels, reorder points, and MOQ-adjusted economic order quantities, while prioritizing the highest-risk items by financial exposure.

---

## Dataset

| Field | Detail |
|---|---|
| Source | Kaggle — [Dynamic Inventory Analytics](https://www.kaggle.com/datasets/andrewniko/dynamic-inventory-dataset-kaizen-analytics) |
| Author | Kaizen Analytics |
| Sales Records | 33,919 orders across 290 active SKUs |
| Period | January 2021 – January 2023 (25 months) |
| Core Tables | `Sales Data` (orders), `Inventory Control` (stock, cost, lead times), `SKU Items` (catalog) |

---

## Methodology

### Data Preparation
- Verified date formats and numeric fields across sales and inventory records.
- Added auxiliary calendar columns (`Month-Year`, `Year`, `Month`, `Week`).
- Built a 25-month × 290-SKU demand pivot table to calculate monthly mean and standard deviation per SKU.

### Parameters Calculated

| Parameter | Formula | Notes |
|---|---|---|
| Avg Daily Demand | `Avg Monthly Demand / 30` | Derived from 25-month history |
| Std Dev Daily | `Std Dev Monthly / √30` | Converted to daily scale to match lead time units |
| Z Score | `NORM.S.INV(Service Level)` | 95% service level → `Z = 1.645` |
| Safety Stock | `Z × Std Dev Daily × √Avg Lead Time` | Buffer for demand variability during replenishment |
| Reorder Point | `(Avg Daily Demand × Avg Lead Time) + Safety Stock` | Purchase-order trigger threshold |
| Annual Demand | `Avg Daily Demand × 365` | Annualized demand for EOQ |
| EOQ | `√(2 × Annual Demand × Order Cost / (Holding Rate × Unit Cost))` | Optimal economic order quantity |
| Adjusted EOQ | `CEILING(EOQ, MOQ)` | Rounded up to supplier minimum order quantity |
| Inventory Gap | `MAX(Reorder Point - Current Stock, 0)` | Units short of reorder point |
| Value at Risk | `Inventory Gap × Unit Cost` | Direct financial exposure per SKU |

### Configurable Parameters

| Parameter | Default Value | Description |
|---|---|---|
| Service Level | 95% | Target cycle service level |
| Order Cost | $50 | Fixed administrative cost per purchase order |
| Holding Cost Rate | 25% | Annual carrying cost as % of unit cost |
| MOQ | 100 | Supplier minimum order quantity |

### Stock Status Classification

| Status | Condition |
|---|---|
| `CRITICAL` | Current Stock < Safety Stock |
| `REORDER` | Safety Stock ≤ Current Stock < Reorder Point |
| `OK` | Current Stock ≥ Reorder Point |

---

## File Structure

```text
02_inventory_parameters/
├── 02_inventory_parameters.xlsx
├── images/
│   └── 01_stock_status_value_at_risk.png
└── README.md
```

**Workbook Sheets:**

| Sheet | Description |
|---|---|
| `Raw Data - Sales` | Original sales order history |
| `Raw Data - Inventory` | Current stock, unit costs, and lead times per SKU |
| `Raw Data - SKU` | Product reference table |
| `Raw Data - Warehouse` | Warehouse location mapping |
| `Clean Data` | Cleaned sales records with auxiliary date columns |
| `Demand Analysis` | Monthly demand pivot table with SKU mean, standard deviation, and totals |
| `Inventory Parameters` | Full SKU-level safety stock, ROP, EOQ, gap, and value-at-risk model |
| `Pivot` | Supporting pivot summaries feeding the executive dashboard |
| `Dashboard` | Executive KPI summary, stock status distribution, and top risk items |

---

## Results Preview

![Stock Status and Value at Risk](images/01_stock_status_value_at_risk.png)

---

## Key Findings

1. **49% of SKUs require immediate action:** 83 SKUs are below safety stock (`CRITICAL`) and 60 are below reorder point (`REORDER`), while 147 remain adequately stocked (`OK`).
2. **SKU `1295CA` is the single largest exposure** at $3.4M in value at risk.
3. **High risk concentration:** The top 10 SKUs by value at risk account for ~$18.7M ($18.67M) in combined exposure, providing a clear sequence for immediate procurement.
4. **Unit-consistent variability scaling:** Monthly demand standard deviation is scaled by `1 / √30` before multiplying by `√Lead Time (days)` so time units remain dimensionally consistent.

---

## Limitations

- **Point-in-time snapshot:** Current stock levels do not reflect open purchase orders or in-transit shipments.
- **Uniform service target:** All SKUs use a 95% service level; in practice, high-priority items often target 98–99% while low-value items use 90%.
- **Estimated carrying cost:** The 25% holding cost rate is an industry benchmark and may differ by warehouse and category.
- **Deterministic lead times:** Safety stock models demand variability using average lead time without incorporating supplier lead-time variance.

---

## Tools Used

- Microsoft Excel (Pivot Tables, `VLOOKUP`, `NORM.S.INV`, `SQRT`, `CEILING`, `MAX`, `COUNTIF`, `COUNTA`, `SUMIF`, configurable parameter inputs, Dashboard Charts)

## Author

**Amit Kumar Behera** · akbehera11@gmail.com · NIT Rourkela
