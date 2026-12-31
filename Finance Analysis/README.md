# Finance Analytics Dashboard (Power BI)

An interactive Power BI dashboard for monitoring financial transactions, customer behaviour, fees, taxes and transaction performance across customer segments and states.

## Business Problem
Management needs one place to track transaction growth, monthly trends, successful and failed transactions, segment and state performance, and year-over-year (YoY) changes.

## Key KPIs
- Total Amount (with YoY comparison)
- Total Transactions
- Average Transaction Value
- Total Fees
- Total Tax

## Dashboard Pages
**1. Overview**

| Visual | Chart type |
|---|---|
| Total Amount by Month | Line / Area chart |
| Total Amount by Transaction Status | Donut chart |
| Total Amount by Customer Segment | Horizontal bar chart |
| Total Amount by State | Horizontal bar chart |
| Transaction Type Analysis (Amount, Fees, Tax, Count) | Matrix / Heatmap |
| Total Amount by Gender | Donut chart |

**2. Details:** a grid view with drill-down to the underlying records.

**Filters:** Year, Dynamic Measure, Occupation, Category

## Files
| File | Description |
|---|---|
| `Finance Analysis.pbix` | Power BI report |
| `finance_transactions.csv` | Transaction data |
| `customers.csv` | Customer data |
| `Business_Requirements.docx` | Project requirements |

## How to Use
1. Download the files.
2. Open `Finance Analysis.pbix` in Power BI Desktop.
3. If you refresh the data and get a file path error, go to **Transform data > Data source settings** and point to your copies of the CSV files.

## Tools
Power BI Desktop, Power Query, DAX
