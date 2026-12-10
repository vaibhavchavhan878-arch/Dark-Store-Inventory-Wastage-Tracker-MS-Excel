# Dark Store – Inventory & Wastage Analysis (Excel)

Excel data analytics project on 10,000 dark-store inventory records (12 stores, 8 categories, 40 SKUs, Jun–Nov 2026).

> **Note:** The dataset is synthetic (generated with realistic patterns). It is not real data.

## Business problem
Quick-commerce dark stores keep stock close to customers. Perishables expire fast, so overstocking causes wastage and understocking loses sales. This project finds where, when and why wastage happens.

## What I did
- Built KPI formulas using SUMIFS, INDEX/MATCH, RANK and IFERROR
- Created store, category, monthly, reason and SKU analysis sheets
- Built an Excel dashboard with KPI cards and charts
- Created PivotTables and PivotCharts
- Added an Assumptions sheet (wastage target, perishable cut-off) that recalculates the analysis
- Wrote insights and recommendations

## Key findings
- Total wastage of ₹4.8 lakh (at cost): 5.2% of stock and 7% of revenue
- Perishables caused 79% of wastage value (8.8% wastage rate vs 2.2% for non-perishables)
- 6 of 12 stores were above the 5% wastage target; Hinjewadi was the worst at 7.5%
- A one-week cold-chain failure at Dwarka pushed wastage to 34%

## Recommendations
- Reduce orders for fast-expiring SKUs at high-wastage stores
- Use markdowns when shelf life is under 24 hours
- Add temperature alerts and backup power in dark stores

## Dashboard
![Dashboard](Dashboard.png)

## Store Analysis
![Store Analysis](Store_Analysis.png)

## Category Analysis
![Category Analysis](Category_Analysis.png)

## Pivot Tables and Charts
![Pivot Store](Pivot_Store.png)
![Pivot Month](Pivot_Month.png)
![Pivot Reason](Pivot_Reason.png)

## Insights
![Insights](Insights.png)

## Files
- `Dark_Store_Inventory_Wastage_Analysis.xlsx` – full workbook

## Tools
Microsoft Excel (formulas, PivotTables, PivotCharts, charts, conditional formatting)
