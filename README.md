
<div align="center">

# UrbanCart | E-Commerce Business Analytics

### PostgreSQL • SQL • Metabase • Business Intelligence

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Metabase](https://img.shields.io/badge/Metabase-509EE3?style=for-the-badge&logo=metabase&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-Advanced_Analytics-172554?style=for-the-badge)
![Business Intelligence](https://img.shields.io/badge/Business-Intelligence-059669?style=for-the-badge)

**Transforming E-Commerce Data into Actionable Business Intelligence**

</div>

---

## Executive Summary

UrbanCart is an end-to-end e-commerce business analytics project addressing 23 business questions using PostgreSQL and Metabase.

The project evaluates sales performance, customer behavior, order cancellations, customer retention, payment preferences and market basket patterns.

It demonstrates relational database management, analytical SQL, KPI development, business intelligence reporting and data-driven decision-making.

---

## Project at a Glance

| Attribute | Details |
|---|---|
| Business Domain | E-Commerce |
| Business Questions | 23 |
| Database Tables | 5 |
| Dashboard Reports | 2 |
| Reported Orders | 1,200 |
| Gross Order Value | 3,351,880 |
| Average Gross Order Value | 2,793.23 |
| Cities Covered | 10 |
| Database | PostgreSQL |
| Visualization | Metabase |

---

## Business Objectives

- Analyze overall e-commerce performance.
- Identify high-performing products and categories.
- Evaluate geographical sales distribution.
- Understand customer purchasing behavior.
- Measure customer retention and repeat-order activity.
- Investigate order cancellation patterns.
- Evaluate payment preferences.
- Identify cross-selling and product bundling opportunities.

---

## Database Architecture

| Table | Description |
|---|---|
| DimCustomers | Customer demographics and registration |
| DimProducts | Product information and categories |
| FactOrders | Order dates, customer identifiers and status |
| FactOrderItems | Product quantities and unit prices |
| FactPayment | Payment methods and recorded amounts |

```mermaid
flowchart TD
    A[DimCustomers] --> B[FactOrders]
    B --> C[FactOrderItems]
    D[DimProducts] --> C
    B --> E[FactPayment]
    C --> F[Sales Analytics]
    E --> G[Payment Analytics]
    B --> H[Customer Analytics]
    F --> I[Metabase Dashboards]
    G --> I
    H --> I
```

---

## Key Performance Indicators

| KPI | Reported Result |
|---|---:|
| Total Orders | 1,200 |
| Gross Order Value | 3,351,880 |
| Average Gross Order Value | 2,793.23 |
| Customers Using Gmail | 76% |
| Cities Covered | 10 |
| Cash on Delivery Records | 488 |
| bKash Payment Records | 349 |
| October–December Returning Customers | 81 |
| October Customers Without December Orders | 17 |

The gross order value was reconciled from the published dashboard aggregates.

The original dashboard includes completed, pending and cancelled orders. Therefore, gross order value should not be interpreted as realized accounting revenue.

Currency designation requires confirmation from the original dataset.

---

## KPI Definitions

| KPI | Calculation |
|---|---|
| Total Orders | COUNT(DISTINCT order_id) |
| Gross Order Value | SUM(quantity × unit_price) |
| Average Order Value | Order value / Eligible orders |
| Average Basket Size | Total units / Eligible orders |
| Completed Order Value | Value of completed orders |
| Cancellation Rate | Cancelled orders / Total orders × 100 |
| Repeat Purchase Rate | Returning customers / Cohort customers × 100 |
| Average Payment Value | Recorded payment amount / Payment records |

---

## Corrected Analytical SQL

### 1. Order-Level Sales and Basket Size

The revised calculation aggregates individual order items before calculating order-level performance.

```sql
WITH order_items AS (
    SELECT
        order_id,
        SUM(quantity) AS total_units,
        SUM(quantity * unit_price) AS order_value
    FROM public."FactOrderItems"
    GROUP BY order_id
),

order_summary AS (
    SELECT
        o.order_id,
        o.status,
        i.total_units,
        i.order_value
    FROM public."FactOrders" o
    JOIN order_items i
        ON o.order_id = i.order_id
)

SELECT
    COUNT(*) AS total_orders,

    SUM(order_value) AS gross_order_value,

    ROUND(
        AVG(order_value::numeric), 2
    ) AS average_order_value,

    ROUND(
        AVG(total_units::numeric), 2
    ) AS average_basket_size,

    COUNT(*) FILTER (
        WHERE status = 'Completed'
    ) AS completed_orders,

    SUM(order_value) FILTER (
        WHERE status = 'Completed'
    ) AS completed_order_value,

    COUNT(*) FILTER (
        WHERE status = 'Cancelled'
    ) AS cancelled_orders,

    COUNT(*) FILTER (
        WHERE status = 'Pending'
    ) AS pending_orders

FROM order_summary;
```

This methodology prevents orders containing multiple product lines from receiving excessive weight in average basket size calculations.

The query includes orders with matching order-item records.

---

## Customer Account-Age Analysis

The original query calculates average order-line value instead of average order value.

The following figures were reconciled from the published dashboard aggregates.

| Months Since Registration | Orders | Gross Order Value | Corrected Average |
|---|---:|---:|---:|
| 0 | 467 | 1,308,570 | 2,802.08 |
| 1 | 355 | 977,750 | 2,754.23 |
| 2 | 279 | 791,020 | 2,835.20 |
| 3 | 99 | 274,540 | 2,773.13 |
| **Total** | **1,200** | **3,351,880** | **2,793.23** |

### Corrected SQL

```sql
WITH order_values AS (
    SELECT
        order_id,
        SUM(quantity * unit_price) AS order_value
    FROM public."FactOrderItems"
    GROUP BY order_id
),

customer_orders AS (
    SELECT
        o.order_id,

        EXTRACT(YEAR FROM AGE(
            o.order_date::timestamp,
            c.created_at::timestamp
        )) * 12

        +

        EXTRACT(MONTH FROM AGE(
            o.order_date::timestamp,
            c.created_at::timestamp
        )) AS account_age_months,

        v.order_value

    FROM public."FactOrders" o

    JOIN public."DimCustomers" c
        ON o.customer_id = c.customer_id

    JOIN order_values v
        ON o.order_id = v.order_id

    WHERE o.order_date::timestamp
          >= c.created_at::timestamp
)

SELECT
    account_age_months,
    COUNT(*) AS total_orders,
    SUM(order_value) AS gross_order_value,

    ROUND(
        AVG(order_value::numeric), 2
    ) AS average_order_value

FROM customer_orders

GROUP BY account_age_months

ORDER BY account_age_months;
```

---

## Customer Retention Analysis

| Metric | Reported Result |
|---|---:|
| October Customer Cohort | 98 |
| Returning Customers in December | 81 |
| Customers Without December Orders | 17 |
| Observed Repeat-Order Rate | 82.65% |

The original cohort includes all recorded order statuses.

The absence of a December order does not establish permanent customer churn.

### Revised Completed-Order Retention

```sql
WITH october_customers AS (
    SELECT DISTINCT customer_id
    FROM public."FactOrders"
    WHERE status = 'Completed'
      AND customer_id IS NOT NULL
      AND order_date::date >= '2025-10-01'
      AND order_date::date < '2025-11-01'
),

december_customers AS (
    SELECT DISTINCT customer_id
    FROM public."FactOrders"
    WHERE status = 'Completed'
      AND customer_id IS NOT NULL
      AND order_date::date >= '2025-12-01'
      AND order_date::date < '2026-01-01'
)

SELECT
    COUNT(*) AS cohort_customers,

    COUNT(d.customer_id)
        AS returning_customers,

    ROUND(
        100.0 * COUNT(d.customer_id)
        / NULLIF(COUNT(*), 0),
        2
    ) AS repeat_purchase_rate

FROM october_customers o

LEFT JOIN december_customers d
    ON o.customer_id = d.customer_id;
```

The completed-order cohort results require execution against the original source data.

---

## Product Performance

Grocery represents the leading product category by reported gross order value.

| Product | Reported Gross Order Value |
|---|---:|
| Lifebuoy Soap 100g | 98,210 |
| Sprite 1L | 98,170 |
| Potato 1kg | 95,790 |
| Sunsilk Shampoo 180ml | 92,590 |

These figures represent recorded merchandise order values rather than independently verified completed sales.

---

## Cancellation Analysis

The original analysis indicates:

- Barishal recorded 173 orders.
- Gazipur recorded a cancellation rate of 27.18%.
- Geographical cancellation patterns provide opportunities for operational investigation.

Customer-level cancellation rates should be calculated using customer IDs rather than names.

```sql
SELECT
    customer_id,

    COUNT(DISTINCT order_id)
        AS total_orders,

    COUNT(DISTINCT order_id) FILTER (
        WHERE status = 'Cancelled'
    ) AS cancelled_orders,

    ROUND(
        100.0
        * COUNT(DISTINCT order_id) FILTER (
            WHERE status = 'Cancelled'
        )
        / NULLIF(COUNT(DISTINCT order_id), 0),
        2
    ) AS cancellation_rate

FROM public."FactOrders"

GROUP BY customer_id

ORDER BY cancellation_rate DESC;
```

Cancellation rates should be interpreted alongside order frequency and legitimate cancellation reasons.

---

## Payment Method Analysis

Payment records and distinct orders represent different analytical measures.

```sql
SELECT
    method AS payment_method,

    COUNT(payment_id)
        AS payment_records,

    COUNT(DISTINCT order_id)
        AS distinct_orders,

    SUM(amount_paid)
        AS recorded_payment_amount,

    ROUND(
        AVG(amount_paid::numeric), 2
    ) AS average_payment_value

FROM public."FactPayment"

GROUP BY method

ORDER BY payment_records DESC;
```

Recorded payment values should not be treated as settled cash or net revenue without payment-status and refund validation.

Orders associated with multiple payment methods may appear in multiple method groups.

---

## Basket Size by Payment Method

```sql
WITH order_baskets AS (
    SELECT
        order_id,
        SUM(quantity) AS total_units
    FROM public."FactOrderItems"
    GROUP BY order_id
),

payment_methods AS (
    SELECT DISTINCT
        order_id,
        method
    FROM public."FactPayment"
)

SELECT
    p.method,

    COUNT(*) AS method_order_pairs,

    ROUND(
        AVG(b.total_units::numeric), 2
    ) AS average_basket_size

FROM payment_methods p

JOIN order_baskets b
    ON p.order_id = b.order_id

GROUP BY p.method

ORDER BY average_basket_size DESC;
```

This implementation prevents repeated payment records from overweighting individual order baskets.

---

## Market Basket Analysis

The revised product-pair methodology aggregates products at order level before calculating co-purchase frequency.

```sql
WITH order_products AS (
    SELECT
        i.order_id,
        i.product_id,

        SUM(i.quantity * i.unit_price)
            AS product_value

    FROM public."FactOrderItems" i

    JOIN public."FactOrders" o
        ON i.order_id = o.order_id

    WHERE o.status = 'Completed'

    GROUP BY
        i.order_id,
        i.product_id
)

SELECT
    a.product_id AS product_a,

    b.product_id AS product_b,

    COUNT(*) AS co_purchase_orders,

    SUM(
        a.product_value + b.product_value
    ) AS combined_pair_value

FROM order_products a

JOIN order_products b
    ON a.order_id = b.order_id
   AND a.product_id < b.product_id

GROUP BY
    a.product_id,
    b.product_id

ORDER BY co_purchase_orders DESC

LIMIT 10;
```

Product co-purchase frequency does not independently establish positive product affinity.

Support, confidence and lift should be evaluated before recommending product bundles.

---

## Dashboard Portfolio

### Dashboard 01 — Sales and Order Analytics

- Overall business performance
- Gross order value
- Product and category performance
- Regional sales distribution
- Order cancellation analysis

[View Dashboard 01](./1.Metabase%20-%20UrbanCart%20project%20analysis.pdf)

### Dashboard 02 — Customer and Payment Analytics

- Customer purchasing behavior
- Customer account-age analysis
- Customer retention
- Payment method analysis
- Market basket analysis
- Daily business reporting

[View Dashboard 02](./2.Metabase%20-%20UrbanCart%20project%20analysis.pdf)

> The original PDF dashboards are preserved as historical portfolio artifacts. Revised analytical definitions and SQL corrections are documented in this README. The dashboard exports have not been regenerated.

---

## Key Business Insights

- UrbanCart recorded approximately 3.35 million in gross order value across 1,200 orders.
- Grocery represents the leading product category by reported merchandise value.
- Approximately 82.65% of October customers also placed recorded orders in December.
- Cash on Delivery and bKash are important recorded payment channels.
- Higher cancellation rates in specific cities indicate opportunities for operational investigation.
- Order-level data aggregation is essential for accurate commercial KPI reporting.

---

## Business Recommendations

- Separate completed-order value from cancelled and pending order values.
- Monitor high-performing product categories.
- Investigate geographical cancellation patterns.
- Develop targeted customer re-engagement campaigns.
- Improve payment reconciliation.
- Validate market basket patterns before introducing product bundles.
- Establish standardized and reproducible KPI reporting.

---

## Repository Contents

| Resource | Description |
|---|---|
| [SQL Analysis](./UrbanCart%20project%20analysis%202.0%20-%20Copy.sql) | Original SQL queries covering 23 business questions |
| [Dashboard 01](./1.Metabase%20-%20UrbanCart%20project%20analysis.pdf) | Sales and order analytics |
| [Dashboard 02](./2.Metabase%20-%20UrbanCart%20project%20analysis.pdf) | Customer and payment analytics |
| README.md | Documentation and analytical corrections |

---

## How to Reproduce

1. Install PostgreSQL.
2. Obtain the original UrbanCart datasets.
3. Create and populate the five relational tables.
4. Validate table keys and relationships.
5. Execute the original SQL queries individually.
6. Apply the revised SQL methodology.
7. Reconcile the analytical results.
8. Connect PostgreSQL to Metabase.
9. Regenerate the dashboards.

---

## Limitations

- Original raw datasets are not included in the repository.
- Gross order value is not necessarily accounting revenue.
- Original dashboards include multiple order statuses.
- Payment records are not necessarily equivalent to distinct orders.
- Short-term customer inactivity does not establish permanent churn.
- Product co-purchase frequency does not establish incremental bundling revenue.
- Revised SQL queries require execution against the original source database.
- Original SQL files and dashboard exports remain unchanged.

---

## Technical Skills Demonstrated

- PostgreSQL
- Advanced SQL
- Common Table Expressions
- Window Functions
- Relational Data Modeling
- Conditional Aggregation
- Customer Retention Analysis
- Market Basket Analysis
- Sales Analytics
- Payment Analytics
- KPI Development
- Metabase Dashboard Development
- Business Intelligence

---

## Author

**Junaed Bogdadi**

Data Analytics | SQL | Business Intelligence

[GitHub Profile](https://github.com/junaed-bogdadi)

---

<div align="center">

**Data-Driven Insights. Reliable Analytics. Better Business Decisions.**

</div>
