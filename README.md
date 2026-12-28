# Inventory Control & Optimization Analytics (Excel)

Two end-to-end Excel inventory analytics projects covering catalog segmentation (ABC-XYZ) and quantitative replenishment policy design (Safety Stock, Reorder Point, EOQ, and Value at Risk).

| # | Module | Scope | Dataset Scale | Folder |
|---|---|---|---|---|
| 1 | Inventory Control: ABC-XYZ Classification | Revenue Pareto segmentation & monthly demand variability matrix | 7,082 SKUs · 107,160 shipped order lines | [`01_inventory_control/`](./01_inventory_control) |
| 2 | Inventory Parameters: Safety Stock, EOQ & Stock Risk | Dynamic reorder points, safety stock, MOQ-adjusted EOQ, and stockout exposure | 290 SKUs · 33,919 orders (25 months) | [`02_inventory_parameters/`](./02_inventory_parameters) |

## Repository Structure

```text
.
├── .gitignore
├── README.md
├── 01_inventory_control/
│   ├── 01_inventory_control.xlsx
│   ├── README.md
│   └── images/
│       ├── 01_abc_pareto.png
│       └── 02_abc_xyz_matrix.png
└── 02_inventory_parameters/
    ├── 02_inventory_parameters.xlsx
    ├── README.md
    └── images/
        └── 01_stock_status_value_at_risk.png
```

## Key Takeaways Across Both Modules

- **Value concentration vs. predictability (`01_inventory_control`):** Class A accounts for 27.8% of SKUs (1,967) and 80% of 3-month sales value, and 87.8% of Class A SKUs exhibit stable or variable demand (A-X or A-Y). Erratic demand (Class Z) is concentrated in low-value C-Z items (2,147 SKUs).
- **Replenishment risk exposure (`02_inventory_parameters`):** 49% of active SKUs (143 of 290) require immediate replenishment — 83 below safety stock (`CRITICAL`) and 60 below reorder point (`REORDER`). The top 10 items alone represent ~$18.7M ($18.67M) in value at risk.

## Tools Used

Microsoft Excel (Pivot Tables, `SUMIF`, `COUNTIF`, `COUNTIFS`, `VLOOKUP`, `NORM.S.INV`, `SQRT`, `CEILING`, `MAX`, Conditional Formatting, configurable parameter controls, and Executive Dashboards).

## Author

**Amit Kumar Behera** · akbehera11@gmail.com · NIT Rourkela
