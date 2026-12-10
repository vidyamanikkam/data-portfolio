# Olist E-Commerce SQL Analysis

## Business Question
Does late delivery hurt customer reviews on the Olist marketplace?

## Dataset
Brazilian E-Commerce Public Dataset by Olist (9 linked tables, about 100K orders from 2016 to 2018).

## Tools Used
- Python
- Pandas
- SQLite
- SQL
- Jupyter Notebook

## Files
- `olist_analysis.ipynb`: all queries, outputs and notes

## Progress
- [x] Loaded 9 tables into SQLite and verified row counts
- [x] Q1: Marketplace size
- [x] Q2: Monthly orders trend
- [x] Q3: Top 10 categories by revenue
- [x] Q4: Order status breakdown
- [x] Q5: Delivery time by state
- [x] Q6: Percentage of late orders
- [x] Q7: Review score, late vs on-time orders (main finding)
- [ ] Q8: Top 10 sellers by revenue
- [ ] Q9: Most popular payment methods
- [ ] Q10: Repeat customers

## Findings

### Q1: Marketplace size
- 99,441 orders
- 99,441 customer records
- 96,096 unique customers (the dataset creates a new customer ID for each order)
- 3,095 sellers
- 32,951 products

### Q2: Monthly orders trend
- Monthly orders grew about 9x from Jan 2017 (800) to Jan 2018 (7,269).
- The peak was Nov 2017 with 7,544 orders, likely a Black Friday effect.
- After that, orders stayed relatively stable at about 6–7K a month.

### Q3: Top categories by revenue
- The top three are health_beauty, watches_gifts and bed_bath_table.
- Health & Beauty generated approximately R$1.26M.
- Watches & Gifts generated approximately R$1.21M.
- Bed & Bath Table generated approximately R$1.04M.
- The top 10 categories together bring in about R$8.5M.

### Q4: Order status breakdown
- 97.02% of orders (96,478) were delivered.
- Canceled and unavailable orders together account for about 1.2%.
- Orders still in progress (shipped, invoiced, processing) have no delivery date, so the delivery analysis uses delivered orders only.

### Q5: Delivery time by state
- Among delivered orders, the slowest states are RR (29.4 days), AP (27.2 days) and AM (26.4 days).
- All 10 slowest states are in northern and northeastern Brazil, likely because they are far from the main seller hubs.
- Smaller states have fewer orders, so their average delivery times should be interpreted carefully.

### Q6: Late deliveries
- 8.11% of delivered orders (7,826 of 96,470) arrived after the estimated delivery date.
- 8 orders marked "delivered" had no delivery date and were excluded.
- RR, AP and AC have fewer than 100 orders each, so their averages are less reliable.
- Larger states such as PA (946 orders) and CE (1,279 orders) are also slow, at 21 to 24 days.

### Q7: Impact of late delivery on customer reviews (Main Finding)
- On-time deliveries (88,653 orders) received an average review score of 4.29 out of 5.
- Late deliveries (7,700 orders) received an average review score of 2.57 out of 5.
- The difference in average review scores is 1.72 points.
- Customers who received late deliveries gave considerably lower ratings than customers who received on-time deliveries.
- The results indicate a strong association between delivery delays and lower customer satisfaction.

**Business Insight:** Improving delivery performance may help improve customer satisfaction and review scores.

## Data Notes
- The trend analysis covers Jan 2017 to Aug 2018 only. 2016 and Sep–Oct 2018 are incomplete in the dataset, so they were excluded.
- Revenue figures are product prices in Brazilian reais (R$), excluding freight.
- Q6 and Q7 have slightly different order counts because Q7 also requires matching customer review records. The difference should be validated before final reporting.
- Q7 compares average review scores and shows an association; it does not establish that late delivery alone causes lower ratings.
