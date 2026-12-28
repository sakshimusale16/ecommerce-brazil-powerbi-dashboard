# E-commerce Sales and Delivery Dashboard (Power BI)

An interactive three-page Power BI report on about 99K e-commerce orders placed in Brazil between 2016 and 2018. It looks at where revenue comes from, how reliable delivery is, and how late delivery relates to customer ratings.

## Dashboard

### 1. Sales Overview
![Sales Overview](sales_overview.png)

### 2. Delivery & Reviews
![Delivery and Reviews](delivery_reviews.png)

### 3. Key Insights
![Key Insights](key_insights.png)

## Key findings

| Finding | Evidence |
|---|---|
| Revenue grew strongly | Up 137% in Jan-Aug 2018 compared with Jan-Aug 2017 |
| Sales are concentrated | São Paulo generates about 38% of revenue; the top three states about 63% |
| Customers rarely return | 99K orders from 95K customers, just over one order each |
| Late delivery goes with poor ratings | Late orders average 2.3 stars; on-time orders average 4.3 |
| Delivery slipped at key times | Late rate reached 12% in Nov 2017 and 19% in Mar 2018, against 6.77% overall |

## Recommendations

1. **Prepare for peak months:** add courier capacity before November.
2. **Fix Rio de Janeiro first:** it is the second-largest state by revenue, and about 12% of its deliveries are late.
3. **Protect ratings when orders are late:** alert customers early and set realistic delivery dates.
4. **Reduce dependence on São Paulo:** test promotions in Rio de Janeiro and Minas Gerais.

## How it was built

**Data preparation (Power Query)**
- Loaded seven CSV files: orders, order items, customers, products, sellers, payments and reviews
- Added a date-only order column to link with the calendar table
- Replaced blank product categories with "Unknown" so their revenue is still counted
- Standardised the capitalisation of category names
- Removed the review title column, which was mostly empty

**Data model**
- Seven related tables plus a DAX calendar table (`DimDate`)

**DAX**
- Total Revenue, Total Orders, Total Customers, Average Order Value
- Year-over-year growth for matching periods
- Average delivery days, late delivery %, average review score
- A calculated column labelling each order On Time, Late or Not Delivered

Example:

```dax
Late Delivery % =
VAR Delivered = FILTER(orders, NOT ISBLANK(orders[order_delivered_customer_date]))
VAR Late = FILTER(Delivered, INT(orders[order_delivered_customer_date]) > INT(orders[order_estimated_delivery_date]))
RETURN DIVIDE(COUNTROWS(Late), COUNTROWS(Delivered))
```

## Notes on the analysis

- Revenue is the sum of item prices and excludes delivery charges.
- Orders with no item records are not included in the order and customer counts.
- Monthly charts cover Jan 2017 to Aug 2018, because the months outside that range have too few orders.
- Growth compares January to August in both years, because the 2018 data is incomplete after August.
- The link between late delivery and low ratings is a correlation. It does not prove that lateness is the only cause.

## Tools

Power BI Desktop, Power Query, DAX

## Data

The data was provided as the Target business case in the Scaler programme. It appears to be based on the [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce), an anonymised public dataset listed under the CC BY-NC-SA 4.0 licence (non-commercial use). The raw CSV files are not uploaded separately. This is a learning project.
