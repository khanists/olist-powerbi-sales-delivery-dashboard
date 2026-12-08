# Olist Sales & Delivery Dashboard (Power BI)

An interactive Power BI dashboard that analyzes sales and delivery performance for Olist, a Brazilian e-commerce marketplace. It is a rebuild of my Excel dashboard using a **relational data model, DAX measures, and a calendar table**.

> Note: dashboard labels, table names, and measure names inside the `.pbix` file are in Indonesian. A glossary is included below.

![Olist dashboard](dashboard.png)

## Overview

Business questions answered:
- How does revenue trend month by month?
- Which product categories and states generate the most revenue?
- How often do orders arrive later than estimated, and when did delays spike?

| KPI | Value |
|---|---|
| Total Revenue | R$ 13.2 million |
| Orders | ~96K |
| Average revenue per order | R$ 137.04 |
| Late order rate | 6.8% |

## Dataset

[Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) (Kaggle). Five tables are used: `orders`, `order_items`, `customers`, `products`, and `product_category_name_translation`. Only orders with status **delivered** are analyzed. Monetary values are in Brazilian Real (R$). Data period: Sep 2016 - Aug 2018.

## Data model

The tables are not merged into one flat table. They are connected through relationships:

| From (one side) | To (many side) |
|---|---|
| `orders[order_id]` | `items[order_id]` |
| `customers[customer_id]` | `orders[customer_id]` (1:1, filter direction Both) |
| `products[product_id]` | `items[product_id]` |
| `translation[product_category_name]` | `products[product_category_name]` |
| `Kalender[Date]` | `orders[order_purchase_timestamp]` |

`items` acts as the fact table. The `Kalender` (calendar) table is created with DAX and marked as the date table.

## DAX measures

```
Total Revenue = SUM(items[price])

Jumlah Pesanan = DISTINCTCOUNT(items[order_id])

Rata-rata per Pesanan = DIVIDE([Total Revenue], [Jumlah Pesanan])

Pesanan Terlambat =
CALCULATE(
    DISTINCTCOUNT(items[order_id]),
    FILTER(
        orders,
        orders[order_delivered_customer_date] > orders[order_estimated_delivery_date]
    )
)

Persen Terlambat = DIVIDE([Pesanan Terlambat], [Jumlah Pesanan])

Revenue Bulan Lalu = CALCULATE([Total Revenue], DATEADD(Kalender[Date], -1, MONTH))

Pertumbuhan MoM = DIVIDE([Total Revenue] - [Revenue Bulan Lalu], [Revenue Bulan Lalu])

Revenue YTD = TOTALYTD([Total Revenue], Kalender[Date])
```

Glossary of Indonesian names used in the model:

| Name | Meaning |
|---|---|
| `Ukuran` | Table that holds all measures |
| `Kalender` | Calendar (date) table |
| `Jumlah Pesanan` | Number of orders |
| `Rata-rata per Pesanan` | Average revenue per order |
| `Pesanan Terlambat` | Number of late orders |
| `Persen Terlambat` | Late order rate |
| `Revenue Bulan Lalu` | Previous month's revenue |
| `Pertumbuhan MoM` | Month-over-month growth |

## Findings

- Revenue peaked in Nov 2017 (R$ 987,765) and stayed high throughout 2018.
- The top three categories are `health_beauty`, `watches_gifts`, and `bed_bath_table`.
- SP contributes R$ 5.07 million, or 38.3% of total revenue.
- Overall, 6.8% of orders arrived late, but the rate reached 19% in Mar 2018, almost three times the average. The cause of this spike has not been investigated.

## Excel vs Power BI

This project is the Power BI version of my [Excel dashboard](https://github.com/khanists/olist-excel-sales-delivery-dashboard), built on the same data. The KPIs match in both versions.

| Aspect | Excel | Power BI |
|---|---|---|
| Data structure | One merged table built with Power Query | Five separate tables with relationships |
| Calculations | Measures in the Data Model | DAX measures in a dedicated `Ukuran` table |
| Time dimension | Pivot by month | `Kalender` table and time intelligence |
| Interactivity | Pivot tables and slicers | Slicers that filter every visual |

## Technical notes

1. **Number locale.** My Indonesian regional settings made `price` read as 5890 instead of 58.90. Fixed with *Change Type Using Locale* (English - United States) in Power Query.
2. **Date vs Date/Time.** The late order rate was 8.1% in Power BI but 6.8% in Excel. `order_estimated_delivery_date` contains only a date, while the delivery timestamp includes a time. After converting the columns to **Date**, both versions return 6.8%: an order delivered on the estimated day counts as on time.
3. **Filter direction.** Order counts are calculated from the `items` side (not `COUNTROWS(orders)`), so the numbers respond correctly when filtering by product category.
4. **Delivered filter.** `orders` is filtered to delivered, and `items` is aligned using *Merge Queries* (Inner join) so totals stay consistent.

## Limitations

- 2016 data is very sparse (there are no delivered orders in Nov 2016), so month-over-month growth is extreme early in the period. The late-rate chart is limited to 2017-2018.
- "Late" means the delivery date to the customer is after the estimated delivery date.
- The dashboard is descriptive. It does not analyze the causes of delivery delays.

## Repository contents

- `olist-dashboard.pbix`: Power BI file (open with Power BI Desktop, Windows)
- `dashboard.png`: dashboard screenshot
- `README.md`

## Tools

Power BI Desktop, Power Query, DAX.
