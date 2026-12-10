# Olist E-Commerce SQL Analysis

## Business Question
Does late delivery hurt customer reviews on the Olist marketplace?

## Dataset
Brazilian E-Commerce Public Dataset by Olist.

## Tools Used
- Python
- Pandas
- SQLite
- SQL
- Jupyter Notebook

## Q1 – Key Finding
The Olist marketplace dataset contains:
- 99,441 orders
- 99,441 customers
- 3,095 sellers
- 32,951 products

This analysis provides an overview of the marketplace size and its operations.

## Progress
- [x] Loaded 9 tables into SQLite
- [x] Q1: Marketplace size
- [x] Q2: Monthly orders trend
- [x] Q3: Top 10 categories by revenue
- [ ] Q4-Q10: in progress

## Key findings so far
- Monthly orders grew about 9x from Jan 2017 to early 2018, peaking in Nov 2017 (7,544 orders, likely a Black Friday effect), then flattened at about 6-7K a month. Sep-Oct 2018 and 2016 are incomplete in the data, so I excluded them from the trend.
- Top categories by revenue are health_beauty, watches_gifts and bed_bath_table. The top 10 categories together account for about R$8.5M.
