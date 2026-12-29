# Aster Consumer Products: Excel Sales and Profitability Dashboard

A two-page interactive Excel dashboard (PivotTables, slicers and charts) analysing two years of sales for a fictional consumer-goods company. It answers where sales and margin come from, how promotions affect profitability, and where returns and stock shortfalls cost money.

> **Note:** this is a training project built on a **synthetic dataset** (a fictional FMCG company). It is not client work and the figures are not real.

## Dataset
- 120,000 sales lines, 1 January 2024 to 31 December 2025, in PKR (excluding tax)
- 4 regions, 12 cities, 4 channels (General Trade, Modern Trade, Wholesale, E-commerce), 240 customer accounts, 30 SKUs in 6 categories
- Contribution = Net sales - COGS - Fulfilment cost (before fixed overheads)
- Dataset provided as part of a course exercise: [add the course or source name here]

## Tools Used
Excel · PivotTables · slicers (shared across both pages) · PivotCharts and combo charts · data-validation checks · written insights and recommendations

## Dashboard Pages
1. Commercial Overview - net sales, contribution, contribution margin, year-over-year growth, monthly comparison, category mix, regional contribution, top 10 SKUs
2. Profitability and Service - weighted discount, unit return rate, fill rate, return credit, promotion economics, returns by reason, category fill rate, region by channel margin

**Key Findings (2025 baseline)**
- PKR 1,377.1m net sales and PKR 538.1m contribution (39.1% margin), with sales up 15.4% on 2024. Every month of 2025 beat the same month of 2024.
- Laundry leads sales at PKR 355.2m (25.8%), while Packaged Foods has the lowest margin (21.7%).
- Central region has the highest contribution (PKR 189.2m). The top 10 SKUs deliver 56.9% of sales.
- Price promotions earn a 31.7% margin versus 43.8% with no promotion. The dashboard notes this is not proof of cause and recommends testing before acting.
- Fill rate is 99.0%, but Hair Care is lowest at 98.5% and weakest in the West (96.3%), which points to a supply shortfall rather than weak demand.
- Returns cost PKR 18.4m (1.3% of units).** Damage is the top reason at PKR 6.14m (33.3%).
- Best margin: West x Wholesale (41.0%). Weakest: South x E-commerce (27.4%).**

Recommendations (from the dashboard)
- Prioritise Skin Care and Hair Care SKUs in Central and South, where growth is highest.
- Review price promotion depth in E-commerce and Packaged Foods.
- Rebuild Hair Care safety stock in the West and tighten packing to reduce damaged returns.



The full dashboard is also available as a PDF: [Aster_Consumer_Products_Dashboard.pdf](Aster_Consumer_Products_Dashboard.pdf)

Files
```
aster-consumer-products-excel-dashboard/
├── screenshots/
├── Aster_Consumer_Products_Dashboard.pdf
└── README.md
```
The Excel workbook (about 28 MB) is not stored in this repository. It is available on request.
