# Customer-Shoping-Behavior
Analyzed 3,900 customer shopping records using Python (pandas), SQL (MySQL) and Power BI. Built an interactive dashboard showing revenue and sales trends by category, age group, gender and subscription status.
# Customer Shopping Behavior Dashboard

A one-page Power BI dashboard that explores revenue, sales volume and customer segments across 3,900 customer records.

<!-- Add a screenshot: save it as dashboard.png next to this file, then remove these comment markers.
![Dashboard preview](dashboard.png)
-->

## Headline numbers

| Metric | Value |
|---|---|
| Customers | 3,900 |
| Total revenue | 233,081 |
| Average purchase amount | 59.76 |
| Average review rating | 3.75 |

## What's in the report

- **KPI cards:** number of customers, average review rating and average purchase amount.
- **Subscription status:** donut chart of customers by subscription status.
- **Category:** revenue and sales count by product category.
- **Age group:** revenue by age group.
- **Gender:** revenue by gender.
- **Slicers:** subscription status, gender, category and shipping type.

## Key insights

These figures are for the full, unfiltered dataset.

- Clothing brings in the most revenue (104,264, about 45%), followed by Accessories (74,200, about 32%).
- Male customers account for about 68% of revenue. This reflects their share of records, as average purchase amounts are similar (59.54 male, 60.25 female).
- 27% of customers are subscribers. Their average purchase (59.49) is close to that of non-subscribers (59.87).
- Revenue is spread fairly evenly across age groups, with Young Adults highest (62,143).

## Data

The report uses one table, `sales`, with one row per customer.

| Group | Columns |
|---|---|
| Customer | `customer_id`, `age`, `age_group`, `gender`, `location`, `subscription_status` |
| Product | `item_purchased`, `category`, `size`, `color`, `season` |
| Transaction | `purchase_amount`, `review_rating`, `shipping_type`, `discount_applied`, `payment_method` |
| History | `previous_purchases`, `frequency_of_purchases`, `purchase_frequency_days` |

Age groups: Young Adult (18–31), Adult (32–44), Middle-Aged (45–57), Senior (58–70).

## DAX measures

```DAX
Number of Customers = COUNT('sales'[customer_id])
Average Purchase Amount = AVERAGE('sales'[purchase_amount])
Average Review Rating = AVERAGE('sales'[review_rating])
```

## Tools

- Power BI Desktop
- MySQL (data source, connected through ODBC)
- DAX

## How to run

1. Clone or download this repository.
2. Open `ss.pbix` in Power BI Desktop. The imported data is saved in the file, so you can explore it without a database.
3. To refresh the data, create a MySQL database named `customer_shopping_behavior` with a `sales` table containing the columns above. Then set up an ODBC data source (DSN) named `MySQL_PowerBI` that points to your server.
