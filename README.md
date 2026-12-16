# Supermarket Sales Dashboard (Excel)

A one-sheet Excel dashboard that tracks supermarket sales: revenue, profit, margin and transaction volume. It's built with Pivot Tables, Pivot Charts and Slicers, so you can click through the numbers instead of reading a static report.

The data is synthetic, from a public data analysis challenge, so it isn't real company data. I used it to practise the full path from raw data to a finished dashboard.

## What I did

1. **Cleaned the data.** I turned the raw transactions into one clean `Master Data` table and added calculated fields for `PROFIT` and `PROFIT MARGIN`.
2. **Built the pivot tables.** They summarise the data by time, product, sales channel and payment method.
3. **Designed the dashboard.** I connected Slicers and Pivot Charts, so one click filters everything at once.

## What the dashboard shows

The top of the dashboard has four KPIs:

- Total revenue
- Gross profit
- Profit margin %
- Total number of transactions

Below them are four views:

| View | Chart type | What it answers |
| :--- | :--- | :--- |
| Profitability trends | Line and area charts | How do revenue and profit move month by month and year by year? |
| Product performance | Ranked bar and column charts | Which products and categories make the most profit? |
| Sales channels | Breakdown tables | How do channels such as direct sales and wholesalers compare? |
| Payment methods | Distribution charts | How are payments split across `PAYMENT METHODS`? |

## Skills I practised

- Data cleaning and calculated fields
- Building a single reliable data source (`Master Data`) that every chart reads from
- Pivot Tables and Pivot Charts
- Slicers and report connections for filtering
- Choosing chart types that make the numbers easy to read

## Files

| File | What it is |
| :--- | :--- |
| `Supermarket Sop Managerial Dashboard.xlsx` | The finished dashboard, with all pivot tables and calculations |
| `Input Data.csv` | The original transaction data, unchanged |
| `Master Data.csv` | The cleaned dataset that feeds the dashboard |
| `Analysis.xlsx` | The pivot tables and calculations from the analysis sheet |

## How to use it

Download `Supermarket Sop Managerial Dashboard.xlsx` and open it in Microsoft Excel. Use the Slicers to filter the dashboard.
