# Jewelry & Diamond Retail — Data Cleaning and Executive Dashboard

## Overview
This project simulates a real-world business analytics workflow for a multi-store jewelry and diamond retailer in Mumbai. It covers the full pipeline from messy raw transaction data to a single-page executive dashboard used for inventory, pricing, and sales decision-making.

The dataset (123,830 rows) combines sales transactions and inventory records across 9 store locations, covering Gold, Diamond, Silver, and Platinum jewelry from 2022–2025.

## Business Problem
Retail and inventory data is rarely clean when it comes out of a real POS/ERP system. This project tackles that directly: inconsistent formats, missing values, duplicate records, and data entry errors were cleaned and validated before any analysis was built — mirroring the kind of first-pass reporting work expected in an MIS or Data Analyst role.

## Tools Used
- **Microsoft Excel** — initial data inspection and validation
- **Power Query (Excel)** — data cleaning, transformation, and standardization at scale (120,000+ rows)
- **Power BI** — data modeling, DAX measures, and executive dashboard design
- **DAX** — custom measures for revenue, inventory aging, discount analysis, and customer metrics

## Data Cleaning (Power Query)
- Standardized 6 inconsistent date formats (DD-MM-YYYY, MM/DD/YYYY, YYYY-MM-DD, DD/MM/YY, "DD Mon YYYY", YYYY/MM/DD) using Locale-based conversion split by format group
- Standardized inconsistent store location names and metal purity labels (e.g. `18k`, `18 Karat`, `18K` → one consistent value) using a mapping-table + Merge Queries approach
- Identified and removed **1,807 duplicate transaction records** — correctly excluding the auto-generated OrderID from the duplicate check, since duplicate entries share content but never share a system-assigned ID (a common real-world POS double-entry scenario)
- Flagged (not deleted) invalid transaction records with negative or zero prices, preserving the full audit trail rather than silently dropping rows
- Flagged outlier product weights per category using threshold-based conditional logic
- Handled missing values contextually per column (e.g. blank Karat/Purity is expected for diamonds, but flagged as "Not Recorded" for Gold/Silver/Platinum where it represents a genuine data gap)

## Dashboard (Power BI)
A single-page executive dashboard designed to answer five core business questions in one view:
- **KPIs:** Total Revenue, Total Orders, Average Order Value, Dead Stock Value, Repeat Customer Rate
- **Trend analysis:** Revenue by month, Revenue by category
- **Risk/loss analysis:** Average discount % by store (identifying over-discounting), Top slow-moving subcategories by average days in inventory
- **Actionable detail:** Top 10 dead stock SKUs ranked by cost value tied up (not just by age)
- **Interactivity:** Year, store, and category filtering via slicers

## Key DAX Measures
```
Total Revenue = CALCULATE(SUM(Sales[FinalPrice_INR]), Sales[PriceStatus] <> "Error/Refund")
Total Orders = DISTINCTCOUNT(Sales[OrderID])
Average Order Value = DIVIDE([Total Revenue], [Total Orders])
Dead Stock Value = CALCULATE(SUM(Sales[CostPrice_INR]), Sales[StockStatus] = "In Stock", Sales[DaysInInventory] > 180)
Repeat Customer Rate = DIVIDE(CALCULATE(COUNTROWS(Sales), Sales[CustomerType] = "Repeat"), COUNTROWS(Sales))
```

## Files in This Repository
```
├── README.md
├── data/
│   └── jewelry_diamond_sales_inventory.csv   (raw, uncleaned source data)
├── excel/
│   └── jewelry_data_cleaning.xlsx            (Power Query cleaning workflow)
├── powerbi/
│   └── jewelry_executive_dashboard.pbix      (final dashboard)
└── screenshots/
    └── dashboard_overview.png
```

## Note on the Data
This dataset was synthetically generated to closely mirror real jewelry retail business patterns (metal rates, making charges, karat/purity conventions, GST, seasonal demand, discount behavior), including intentionally realistic data-quality issues for cleaning practice. It is not sourced from an actual company's records.

## Skills Demonstrated
Excel • Power Query (M) • Power BI • DAX • Data Cleaning • Data Validation • Business Intelligence • Dashboard Design • Inventory Analysis • MIS Reporting
