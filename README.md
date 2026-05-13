# E-Commerce Sales Dashboard — Power BI

## Overview
3-page interactive Power BI dashboard built on MySQL
e-commerce database tracking 15 KPIs across 12 months
with 10+ DAX measures.

## Dashboard Pages

| Page | Description |
|------|-------------|
| Sales Overview | Revenue trends, KPIs, order analysis |
| Customer Analysis | CLV segments, regional ranking, drill-through |
| Product Performance | Product rankings, category matrix |

## Key Features
- 15 KPIs across 3 dashboard pages
- 10+ DAX measures including rolling averages and RANKX
- Drill-through reports on customer and category level
- Conditional formatting with color scale on matrix
- ETL pipeline across 5 connected MySQL views
- Data storytelling with insight text boxes

## DAX Measures
| Measure | Purpose |
|---------|---------|
| Total Revenue | Base revenue measure |
| Total Orders | Completed orders count |
| Avg Order Value | Revenue per order |
| Repeat Purchase Rate | Orders per customer |
| Total Units Sold | Units from completed orders |
| Rolling 3M Avg Revenue | 3 month rolling average |
| Regional Revenue Rank | RANKX on state revenue |
| Champion Customers | CLV segment count |
| At Risk Customers | At risk segment count |
| Revenue per Unit | Revenue divided by units |

## Data Sources (5 MySQL Views)
- vw_order_details
- vw_customer_segments
- vw_monthly_revenue
- vw_category_performance
- vw_product_performance

## Resume Points Proved
- 15 KPIs across 12 months
- 10+ DAX measures including YoY growth and rolling averages
- Dynamic regional ranking using RANKX
- Drill-through reports
- Conditional formatting
- ETL across 5 connected data sources
- Data storytelling with executive level insight boxes

## Screenshots
![Sales Overview](screenshots/Sales_Overview.png)
![Customer Analysis](screenshots/Customer_Analysis.png)
![Product Performance](screenshots/Product_Performance.png)
