# Online Retail Sales: Cleaning and Exploratory Analysis

## Questions
When do sales peak? Which countries and products earn the most? How much depends on top customers?

## Data
[UCI Online Retail II](https://archive.ics.uci.edu/dataset/502/online+retail+ii), December 2009 to December 2011.

## Cleaning
Started with 1,067,371 rows and ended with 1,003,211. Removed duplicates, cancellation lines, zero or negative values, non-product codes and three large reversed sales.

## Findings
1. Revenue peaks in November in both years, nearly three times the February low.
![Monthly revenue](monthly_revenue.png)
2. The UK brings in about 85% of revenue.
![Top countries](top_countries.png)
3. The Regency Cakestand 3 Tier is the top product by revenue.
![Top products](top_products.png)
4. The top 20% of identified customers bring 77% of their revenue.

## Recommendations
Prepare stock by September, retain top customers and test growth outside the UK.

## Limitations
Only the 10 largest sales were checked for later cancellations. Many rows have no customer ID, and December 2011 is incomplete.

## Tools
Python, pandas, Matplotlib, Jupyter
