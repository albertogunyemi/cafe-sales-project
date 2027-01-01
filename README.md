# Café Sales Analysis (Excel)

![Café sales dashboard](dashboard.png)

## Business questions
1. Which items earn the most and sell the most?
2. How do sales change by month and day?
3. How do customers pay, and do they eat in or take away?
4. What could increase sales?

## Data
10,000 synthetic transactions from [Kaggle](https://www.kaggle.com/datasets/ahmedmohamed2003/cafe-sales-dirty-data-for-cleaning-training), with blank, ERROR and UNKNOWN values.

## Cleaning
Raw data kept unchanged. Recovered 527 prices, 456 quantities, 479 totals and 489 item names. Values that could not be proved stayed Unknown or blank.

## Findings
- Salad earned the most: $19,095 of $89,096 (about 21%).
- Coffee sold the most units among identified items.
- Monthly revenue was fairly steady; Wednesday was about 6% below Thursday.
- Recorded payment methods and locations were evenly split.

## Recommendations
- Test a salad and drink combo.
- Try a midweek offer.
- Make payment method and location compulsory at the till.

## Limitations
Synthetic data, no costs (so no profit), about 40% of locations and 32% of payment methods missing, and some items and dates missing.

## Files
- `cafe sales project.xlsx`: raw data, cleaning, pivot tables, log and dashboard
- `cafe_sales_raw.csv`: the original data
