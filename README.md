# E-commerce-Sales-Performance-Analysis — SQL + Power BI

An end-to-end business analytics project on a 5-table e-commerce database, using MySQL for analysis and Power BI for interactive reporting.

📊 Overview :—
This project analyzes e-commerce transaction data to answer 20+ business questions across sales, customers, products, time trends, regions, and returns — then visualizes the key findings in an interactive Power BI dashboard.
Data model: `Customers`, `Products`, `Orders`, `OrderDetails`, `Regions`

🛠️ Tools Used :—
MySQL — joins, CTEs, window functions, subqueries, case-based segmentation
Power BI — KPI cards, trend analysis, category/region breakdowns
📁 Repository Structure
```
├── sql/
│   ├── 1\_General\_Sales\_Insights.sql       # Total revenue, AOV, revenue by product/category
│   ├── 2\_Customer\_Insights.sql            # Top customers, repeat rate, CLV, RFM-style segmentation
│   ├── 3\_Product\_\_\_Order\_Insights.sql     # Best-selling products, return rates by category
│   ├── 4\_Temporal\_Trends.sql              # Monthly sales trends, AOV over time
│   ├── 5\_Regional\_Insights.sql            # Order volume and revenue by region
│   └── 6\_Return\_\_\_Refund\_Insights.sql     # Return rates by category/region, frequent-return customers
└── E-Commerce.pbix                        # Power BI dashboard
```

🔍 Key Business Questions Answered :—
What is the total revenue, and how does it change excluding returns?
What is the average order value (AOV), overall and by month/region?
Who are the top 10 customers by revenue, and what is the repeat customer rate?
What is each customer's lifetime value (CLV), and how do customers segment by spend (Platinum/Gold/Silver/Bronze)?
Which products sell the most by quantity and by revenue?
Which products and categories have the highest return rates?
How does order volume and revenue vary by region?
Which customers return items most frequently?

📈 SQL Techniques Demonstrated :—
Multi-table joins across a normalized schema
Common Table Expressions (CTEs) for layered aggregation
Window functions (`ROW\_NUMBER()`) for time-between-orders analysis
`CASE`-based customer segmentation
Self-joins and correlated subqueries

📊 Power BI Dashboard :—
The dashboard (`E-Commerce.pbix`) includes:
KPI cards: Total Revenue, Revenue Excluding Returns, Average Order Value, Return Rate %, Repeat Customer Rate
A revenue trend line chart
Category-wise and region-wise revenue breakdowns
A top-customers table

👤 Author :—
Samineni Durga Sai Sri Prakash
MBA (Business Analytics) 
https://www.linkedin.com/in/samineni-prakash 
Mail-officialsaiprakash08052002@gmail.com
