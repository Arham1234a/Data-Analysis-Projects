# Mobile Sales Dashboard

A Power BI dashboard for comparing mobile phone sales across 19 cities, 5 brands and 15 models. The data covers 9 October 2021 through 8 October 2024.

[Open the performance report](./Mobile%20Sales%20-%20Power%20BI%20Performance%20Report.pdf) · [Download the Power BI file](./Interactive%20Dashboard%20Project.pbix?raw=true)

![Mobile sales dashboard with the full period selected](./images/dashboard.png)

## Sales overview

| Metric | All months | April across all years |
| --- | ---: | ---: |
| Sales value | 769,204,987.97 | 62,464,152.69 |
| Phones sold | 19,150 | 1,528 |
| Transactions | 3,835 | 311 |
| Average unit price | 40,114.04 | 41,186.52 |

Sales value sums quantity multiplied by unit price for each transaction. Average unit price gives each transaction equal weight. The cards display rounded figures. The source does not specify a currency.

## Key findings

- Apple led Samsung by 1,577,675.47 in sales value, with only nine more phones sold.
- The iPhone SE sold 1,430 units and the Vivo Y51 sold 1,429. The Vivo Y51 ranked fourth by sales value despite ranking second by volume.
- Delhi and Mumbai together contributed 43.04% of sales value.
- UPI was the most common payment method, with 1,011 transactions. Debit and credit cards followed with 948 and 947.

## Explore the dashboard

1. Download the PBIX file and open it in Power BI Desktop. The imported data is embedded, so you can explore it without refreshing.
2. Clear the month selection and set all four dropdowns to **All** to see the full period.
3. Select a month, mobile model, payment method, brand or weekday to compare sales, customer ratings and purchase volume.
4. Select **April** to reproduce the view below. This combines April 2022, 2023 and 2024. Xiaomi led those months with 13,532,983.81 in sales.

![Power BI dashboard with April selected](./images/april.png)

## Data and implementation

[Download the sales dataset (CSV)](./mobile%20data.csv?raw=true)

`mobile data.csv` contains all 3,835 transactions and 14 original columns from Sheet1 of the Power BI Masterclass workbook `Day - 30 - Mobile Sales Data.xlsx`. Power Query combines Day, Month and Year into Sale Date and expands weekday abbreviations. The dashboard uses the resulting 12 fields. Four DAX measures calculate sales, units, transaction count and average unit price.

| DAX measure | Calculation |
| --- | --- |
| `Total_sales` | `SUMX('Sales Data', 'Sales Data'[Units Sold] * 'Sales Data'[Price Per Unit])` |
| `Total_quantity` | `SUM('Sales Data'[Units Sold])` |
| `total_transaction` | `COUNTROWS('Sales Data')` |
| `Avg_price` | `AVERAGE('Sales Data'[Price Per Unit])` |

To refresh from a local copy of the original workbook, update its path under **Transform data → Data source settings → Change Source**. The Excel workbook is not included.

The [images](./images/) folder contains the dashboard previews and logo. The [icons](./icons/) folder contains the four KPI icons.
