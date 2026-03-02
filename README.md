# Sales Performance & Revenue Analytics Dashboard

## Overview

This project presents an interactive business intelligence dashboard built to analyze sales performance using a structured relational database. It visualizes key metrics such as total revenue, order volume, average order value (AOV), and monthly sales trends to enable multi-dimensional performance analysis across products and regions.

The analytical transformation logic was implemented at the database layer using a SQL view, and Power BI was directly connected to the MySQL database to ensure data consistency and eliminate manual data handling.

---

## Business Objectives

- Monitor overall revenue and order performance  
- Analyze product line contribution to total sales  
- Evaluate regional and customer distribution patterns  
- Track monthly growth trends and year-to-date performance  
- Support structured, KPI-driven business analysis  

---

## Data Source

This project uses the Classic Models sample relational database (commonly used for learning purposes).

The original database schema and seed data were course-provided materials.  
The analytical SQL view and KPI logic were independently developed for reporting and dashboard purposes.

---

## Data Processing Workflow

1. Utilized the Classic Models relational database in MySQL.
2. Created an analytical SQL view (`sales_data_for_power_bi`) to flatten transactional and dimensional tables.
3. Connected Power BI directly to the MySQL database via the analytical view to ensure consistent metric definitions.
4. Designed KPI-driven visualizations for performance monitoring and reporting.

No manual data manipulation was performed in Excel for dashboard development.

A sample Excel export of the analytical view is provided for documentation and reference purposes only.

---

## Analytical View Logic

The analytical dataset was generated using a SQL view that joins:

- Orders  
- Order Details  
- Customers  
- Products  
- Employees  
- Offices  

The view centralizes transactional and dimensional data into a reporting-ready dataset, simplifying downstream BI consumption.

It computes business metrics such as:

- Sales Value  
- Cost of Sales  
- Revenue breakdown by product line  
- Regional performance metrics  

The SQL query used to generate the analytical view can be found in:

`sql/analytical_view_query.sql`

---

## Key Metrics

- Total Revenue  
- Unique Orders  
- Average Order Value (AOV)  
- Monthly Sales Trends  
- Year-to-Date (YTD) Performance  
- Sales by Product Line  
- Sales by Office and Country  

---

## Insights Generated

The dashboard enables structured performance analysis and supports identification of key business patterns, including:

- Revenue concentration across specific product lines, highlighting core revenue drivers.
- Regional performance differences across offices and customer countries.
- Variations in Average Order Value (AOV) across markets.
- Monthly sales fluctuations and observable growth or decline patterns.
- Cost of sales comparison against revenue to evaluate gross margin trends.

These insights demonstrate how structured relational data can be transformed into actionable business intelligence that supports data-driven performance evaluation and strategic decision-making.

---

## Technical Highlights

- Designed a SQL-based analytical view to flatten a multi-table relational schema
- Implemented aggregation logic for revenue and cost metrics
- Built KPI-driven dashboard with dynamic filtering and drill-down capabilities
- Ensured consistent metric calculation at the database layer

---

## Tools

- MySQL Workbench
- SQL  
- Power BI  

---

## Repository Structure
```
sales-performance-revenue-analytics-dashboard/
│
├── sql/
│   ├──analytical_view_query.sql
│   └── source_database_reference.sql
│
├── data/
│   └── sales_data_view_sample.xlsx
│
├── dashboard/
│   └── sales_performance_dashboard.pbix
│
├── assets/
│   ├── dashboard_overview.png
│   └── dashboard_detailed_view.png
│
├── .gigitgnore
│ 
└── README.md
```

---

## Dashboard Preview

<p align="center">
  <strong>Overview Page</strong><br><br>
  <img src="assets/dashboard_overview.png" width="900">
</p>

<br>

<p align="center">
  <strong>Detailed Analysis Page</strong><br><br>
  <img src="assets/dashboard_detail_view.png" width="900">
</p>

---

## Author
Mario Suryowisnu Wicaksono
Data Analyst | Tech Enthusiast

**LinkedIn:** *www.linkedin.com/in/marioswicaksono*

**Portfolio:** *[marioswicaksono](https://marioswicaksono.my.canva.site/)*
