# Olist E-Commerce SQL Analysis

## Project Overview

This project analyzes the Brazilian E-Commerce Public Dataset by Olist to understand marketplace performance, customer behavior, sales trends, and delivery performance.

The main business question is:

**Does late delivery affect customer review scores on the Olist marketplace?**

Using SQL and Python, I explored order trends, product categories, seller performance, payment methods, delivery times, and repeat customers.

## Dataset

- **Dataset:** Brazilian E-Commerce Public Dataset by Olist
- **Period:** 2016–2018
- **Tables:** 9 relational tables
- **Orders:** Approximately 100,000

## Tools & Technologies

- Python
- Pandas
- SQLite
- SQL
- Jupyter Notebook
- GitHub

## Project Files

- `olist_analysis.ipynb` – SQL queries, outputs, analysis, and observations.

## Business Questions & Analysis

| No. | Business Question | Status |
|---|---|---|
| Q1 | What is the overall marketplace size? | Completed |
| Q2 | How do monthly orders change over time? | Completed |
| Q3 | Which product categories generate the highest revenue? | Completed |
| Q4 | What is the breakdown of order statuses? | Completed |
| Q5 | Which states have the longest delivery times? | Completed |
| Q6 | What percentage of orders are delivered late? | Completed |
| Q7 | Do late deliveries affect customer review scores? | Completed |
| Q8 | Who are the top 10 sellers by revenue? | Completed |
| Q9 | Which payment methods are most commonly used? | Completed |
| Q10 | How many customers place repeat orders? | Completed |

## Key Findings

### Q1 – Marketplace Size

- Total orders: 99,441
- Unique customers: 96,096
- Total sellers: 3,095
- Total products: 32,951

### Q2 – Monthly Orders Trend

- Monthly orders increased significantly from January 2017 to January 2018.
- Orders grew from 800 in January 2017 to 7,269 in January 2018.
- November 2017 recorded the highest number of orders, with 7,544.

### Q3 – Top Product Categories by Revenue

The top three revenue-generating categories were:

1. Health & Beauty
2. Watches & Gifts
3. Bed, Bath & Table

The top 10 categories generated approximately **R$8.5 million** in product revenue.

### Q4 – Order Status Breakdown

- Delivered orders: 96,478 (97.02%)
- Canceled and unavailable orders together accounted for approximately 1.2% of all orders.
- Delivery analysis focused on delivered orders.

### Q5 – Delivery Time by State

The states with the longest average delivery times included:

- RR – 29.4 days
- AP – 27.2 days
- AM – 26.4 days

The 10 slowest states were in northern and northeastern Brazil.

### Q6 – Late Delivery Analysis

- Late deliveries: 7,826
- Delivered orders included in the analysis: 96,470
- Late delivery percentage: 8.11%

Some states had relatively small order volumes, so their average delivery times should be interpreted carefully.

### Q7 – Delivery Performance vs Customer Reviews

Initial query results:

| Delivery Status | Orders | Average Review Score |
|---|---:|---:|
| On Time | 88,653 | 4.29 / 5 |
| Late | 7,700 | 2.57 / 5 |

The average review score for late deliveries was 1.72 points lower than for on-time deliveries.

**Observation:** Late delivery is strongly associated with lower customer review scores. This analysis shows an association and does not establish that delivery delays alone caused lower ratings.

*Note: Order counts should be validated against Q6 because the review join includes only orders with matching review records.*

### Q8 – Top 10 Sellers by Revenue

To identify the highest-revenue sellers, I aggregated product prices by seller and ranked them in descending order.

**Finding:** Add the top seller results after reviewing the query output.

### Q9 – Payment Method Analysis

Payment records were grouped by payment type to compare transaction counts, total payment value, and average payment value.

**Finding:** Add the payment method results after reviewing the query output.

### Q10 – Repeat Customer Analysis

Customer purchase history was analyzed using unique customer identifiers to identify customers who placed more than one order.

**Finding:** Add the repeat customer count after reviewing the query output.

## Data Notes & Limitations

- The monthly trend analysis focuses on January 2017 to August 2018 to avoid incomplete periods.
- Revenue calculations use product prices and exclude freight charges.
- Delivery analysis considers delivered orders with valid delivery dates.
- Review analysis includes orders with matching review records.
- The dataset represents historical marketplace activity from 2016–2018.

## Conclusion

This project helped me practice SQL-based business analysis using a relational e-commerce dataset.

The analysis explored sales trends, category revenue, seller performance, payment behavior, customer retention, and delivery performance.

One important observation was that orders delivered late had substantially lower average review scores than orders delivered on time.

**Skills demonstrated:** SQL joins, aggregations, subqueries, CASE statements, GROUP BY, HAVING, data analysis, and business interpretation.
