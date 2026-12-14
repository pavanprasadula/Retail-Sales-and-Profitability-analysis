RETAIL SALES AND PROFITABILITY ANALYSIS

An end-to-end analytics project that turns 51,290 retail order lines (2011–2014) into a star-schema data model and an interactive Power BI report, built to answer one question: where does the business make money, and where does it lose it?

BUSINESS QUESTIONS

- What drives sales and profit?
- Which products, customers, regions and categories perform best or worst?
- How do sales and profit change by month, quarter and year?
- Where is profitability being eroded, and why?
- Which customers are at risk of churn?

TECH STACK

- Data modelling and ETL: SQL Server (T-SQL)
- Semantic model and measures: Power BI, DAX
- Visualisation: Power BI report with drill-through, slicers and bookmarks

DATA MODEL

A flat source file is normalised into a star schema:

- Fact: FACT_TABLE (order-line grain)
- Dimensions: DIM_CUSTOMERS, DIM_PRODUCTS, DIM_LOCATIONS, DIM_SHIPMODE, DIM_ORDER_PRIORITY
- Date: CALENDAR_TABLE (DAX) for time-intelligence measures

REPORT PAGES

1. Executive Summary
2. Sales Analysis
3. Profitability Analysis
4. Customer Analysis
5. Product Analysis
6. Geographic Analysis
7. Root Cause Analysis

Drill-through pages: Sales Decline, Profit Decline, Customer Churn, Regional Performance.

KEY INSIGHTS

Figures are calculated from the source CSV.

- Total sales: $12.64M
- Total profit: $1.47M
- Profit margin: 11.6%
- Orders: 25,035
- Customer IDs: 1,590
- Countries: 147

- Growth: sales rose 90% from 2011 to 2014 ($2.26M to $4.30M), with margin steady at 11–12%.
- Discounting: lines discounted above 20% are 22% of all lines and lost a combined $815K.
- Categories: Technology leads with $4.74M sales at 14.0% margin. Furniture has 32.5% of sales but only 6.9% margin.
- Sub-categories: Tables is the only loss-making sub-category (-$64K).
- Products: 678 of 3,788 product names have a net loss.
- Geography: Turkey (-$98K) and Nigeria (-$81K) are the largest loss-making countries. Southeast Asia earns a 2.0% margin.
- Customers: the top 20% of customer IDs generate 47% of sales.

RECOMMENDATIONS

- Require approval for discounts above 20%.
- Review pricing and discounting for Tables.
- Investigate discount policy in Turkey, Nigeria and Southeast Asia.
- Target retention campaigns at high-value customers.

REPOSITORY STRUCTURE

├── README.txt
├── Global-Superstore.csv                                  # Source data (sample dataset)
├── SQLQuery.sql                                           # Star-schema build script
└── GSS_REPORT_POWER_BI.pbix                               # Power BI report

HOW TO RUN

1. Import Global-Superstore.csv into SQL Server as INDEXES.DBO.GSS, with underscores in column names (for example ORDER_ID, SUB_CATEGORY). Make sure a PROJECTS database exists.
2. Run SQLQuery.sql against PROJECTS, one block at a time. Skip the DROP TABLE FACT_TABLE line on a first build.
3. Open GSS_REPORT_POWER_BI.pbix in Power BI Desktop.
4. Change the data source to your SQL Server instance and refresh.
