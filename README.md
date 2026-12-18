# Power BI Sales Dashboard

A one-page Power BI dashboard analysing electronics sales, built as my first Power BI project.

![Dashboard](dashboard.png)

## What it shows

- **Sales by product** (bar chart)
- **Sales by product category** (donut chart)
- **Sales over time** (line chart)
- **KPI cards** for sales, orders and customers
- **Slicers** for country, product category and order date

## Data

Sample data in the `data/` folder (semicolon-separated CSV files):

| File | Rows | Columns |
|------|------|---------|
| `customers.csv` | 12 | customer_id, first_name, last_name, country, state, city, score |
| `orders.csv` | 100 | order_id, order_date, customer_id, product_name, product_category, quantity, sales |

`orders.customer_id` links to `customers.customer_id`, so the country slicer filters the sales visuals.

Notes:
- Dates in `orders.csv` are `dd/mm/yyyy`.
- `score` is empty for some customers.

## How to open

1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (Windows).
2. Open `My_first_dashboard.pbix`.
3. If Power BI cannot find the data, go to **Home → Transform data → Data source settings** and point it to the CSV files in `data/`.

## Tools

Power BI Desktop, DAX, CSV
