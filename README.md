# UrbanCart | E-Commerce Business Analytics

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Metabase](https://img.shields.io/badge/Metabase-509EE3?style=for-the-badge&logo=metabase&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-Analytics-FF9900?style=for-the-badge)

## Project Overview

UrbanCart is an end-to-end e-commerce analytics project focused on analyzing sales performance, customer purchasing behavior, order cancellations, payment preferences, product performance, and customer retention.

The project uses PostgreSQL to answer 23 business questions and Metabase to transform analytical results into visual dashboards that support data-driven business decisions.

## Business Objectives

- Evaluate overall e-commerce sales and order performance.
- Identify high-performing products, categories, and cities.
- Understand customer purchasing behavior and repeat purchases.
- Analyze order cancellation patterns.
- Evaluate customer payment preferences.
- Identify frequently co-purchased products.
- Support business growth through actionable insights.

## Tools & Technologies

| Tool | Purpose |
|---|---|
| PostgreSQL | Relational database and data analysis |
| SQL | Data extraction, transformation, and analytical queries |
| Metabase | Business intelligence and dashboard visualization |
| GitHub | Project documentation and version control |

## Dataset Overview

The project uses five relational tables representing different aspects of e-commerce business operations.

| Table | Description |
|---|---|
| DimCustomers | Customer demographics, location, email, and registration information |
| DimProducts | Product information and categories |
| FactOrders | Order dates, customer references, and order status |
| FactOrderItems | Order-level product quantities and unit prices |
| FactPayment | Payment methods, transaction details, and payment amounts |

## Key Performance Indicators (KPIs)

| Metric | Result |
|---|---:|
| Total Orders | 1,200 |
| Gross Order Value | Approximately $3.4 Million |
| Customers Using Gmail | 76% |
| Cities Covered | 10 |
| Repeat Customers: October & December | 81 |
| October Customers Not Returning in December | 17 |
| Cash on Delivery Transactions | 488 |
| bKash Transactions | 349 |
| Business Questions Analyzed | 23 |

*Source: Exported Metabase dashboards. Gross order value is calculated from quantity multiplied by unit price across all included order items, without excluding cancelled or pending orders.*

## Business Analysis

### 1. Sales & Revenue Analysis

- Total order volume and gross order value
- Monthly order trends
- Revenue contribution by product category
- Top revenue-generating products
- Average order value (AOV)
- Average basket size
- City-level sales and order performance

### 2. Customer Behavior & Retention Analysis

- Top revenue-generating customers
- Customer email usage patterns
- Gender-based category purchasing behavior
- Purchasing behavior by account age
- Repeat customers across October and December 2025
- Customers active in October but inactive in December

### 3. Order Cancellation Analysis

- City-wise cancellation rates
- Customer-wise cancellation rates
- Completed, pending, and cancelled order patterns
- Relationship between payment methods and order status

### 4. Payment Method Analysis

- Payment method distribution
- Transaction value by payment method
- City-wise payment preferences
- Average payment transaction value
- Average basket size across payment methods

### 5. Product & Market Basket Analysis

- Product price comparison against category averages
- Frequently co-purchased product combinations
- High-value co-purchased product pairs
- Cross-selling and product bundling opportunities

### 6. Daily Business Performance

- Daily order volume
- Total units ordered
- Completed and cancelled orders
- Daily gross order value

## Dashboard Visualization

The SQL analysis is presented through two Metabase dashboard reports.

### Dashboard 01 — Sales, Revenue & Order Analytics

Focus areas:

- Overall business performance
- Sales and revenue trends
- Product and category performance
- Regional sales distribution
- Customer and city-level cancellation rates

[View Dashboard 01 (PDF)](./1.Metabase%20-%20UrbanCart%20project%20analysis.pdf)

### Dashboard 02 — Customer, Payment & Product Analytics

Focus areas:

- Customer purchasing behavior
- Customer retention
- Payment method performance
- Market basket analysis
- Product pricing
- Daily business performance

[View Dashboard 02 (PDF)](./2.Metabase%20-%20UrbanCart%20project%20analysis.pdf)

## Key Business Insights

- UrbanCart recorded 1,200 orders with approximately $3.4 million in gross order value.
- Grocery emerged as the leading revenue-generating product category.
- Cash on Delivery was the most frequently used payment method, followed by bKash and Nagad.
- Barishal recorded 173 orders, indicating strong customer demand.
- Gazipur recorded a cancellation rate of 27.18%, highlighting an opportunity for operational improvement.
- A total of 81 customers placed orders in both October and December 2025, while 17 October customers did not place orders in December.
- Frequently co-purchased products provide opportunities for product bundling and cross-selling.

## Business Recommendations

- Prioritize inventory availability for high-performing product categories.
- Investigate cancellation drivers in cities with higher cancellation rates.
- Design targeted customer re-engagement campaigns.
- Introduce product bundles based on co-purchasing patterns.
- Optimize payment options based on customer preferences.
- Monitor daily and monthly KPIs to support business decision-making.
- Separate completed-order revenue from cancelled and pending order values for more accurate financial reporting.

## SQL Techniques Demonstrated

- INNER JOIN and SELF JOIN
- Aggregate Functions
- Conditional Aggregation
- Common Table Expressions (CTEs)
- Window Functions
- Subqueries
- GROUP BY and ORDER BY
- CASE WHEN Statements
- EXCEPT and INTERSECT
- DATE_TRUNC, AGE, and EXTRACT
- Customer Retention Analysis
- Market Basket Analysis
- Multi-table Relational Analysis

## Analytical Workflow

1. Explore the relational database tables.
2. Define business questions and performance metrics.
3. Develop analytical queries using PostgreSQL.
4. Extract and aggregate relevant business data.
5. Visualize analytical results using Metabase.
6. Interpret findings and develop business recommendations.

## Repository Contents

| File | Description |
|---|---|
| [SQL Analysis](./UrbanCart%20project%20analysis%202.0%20-%20Copy.sql) | SQL queries covering 23 business questions |
| [Metabase Dashboard 01](./1.Metabase%20-%20UrbanCart%20project%20analysis.pdf) | Sales, revenue, and order analytics |
| [Metabase Dashboard 02](./2.Metabase%20-%20UrbanCart%20project%20analysis.pdf) | Customer, payment, and product analytics |
| README.md | Project documentation |

## How to Use This Project

1. Clone or download this repository.
2. Configure a PostgreSQL database with the required tables and source data.
3. Execute the SQL analysis file using PostgreSQL or pgAdmin.
4. Connect the database to Metabase to recreate the visualizations.
5. Explore the exported PDF dashboards for the documented results.

## Analytical Limitations

- The source dataset and database creation scripts are not included.
- The dashboard PDFs are static exports.
- Reported revenue includes order items regardless of order status.
- Average basket size and payment-based metrics should be validated at the individual order level before production use.
- October-to-December inactivity does not necessarily represent permanent customer churn.

## Skills Demonstrated

`SQL` `PostgreSQL` `Metabase` `Business Intelligence` `Data Analysis` `Customer Analytics` `Sales Analytics` `Customer Retention` `Market Basket Analysis` `KPI Reporting` `Data Visualization`

## Author

**Junaed Bogdadi**

Data Analytics | SQL | Business Intelligence | Data Visualization

[GitHub Profile](https://github.com/junaed-bogdadi)

---

This project demonstrates the practical application of SQL and Business Intelligence to solve e-commerce business problems and translate data into actionable business insights.
