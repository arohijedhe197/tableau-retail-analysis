# Retail revenue analysis in Tableau

Four Tableau worksheets explore retail sales for the Tata Group Data Visualisation job simulation on Forage. The original exercise used the Online Retail dataset. This public demo uses **10,000 synthetic transaction rows** with fictional customer IDs. Its values do not represent actual sales.

## Open the workbook

Download [RetailDemo.twbx](./RetailDemo.twbx) using the download button on the file page. Open it in Tableau Desktop 2024.3 or later. Select the four worksheet tabs to explore the views. The packaged workbook includes its Excel data. [RetailAnalysis.twb](./RetailAnalysis.twb) is the same workbook definition in readable XML for source review.

| Worksheet | Question | View |
| --- | --- | --- |
| 1 | How did revenue vary by month in 2011? | Monthly line chart |
| 2 | Which ten countries generated the most revenue, and how many units did they buy? | Revenue and quantity by country |
| 3 | Which customers generated the most revenue? | Top ten customer IDs ranked by revenue |
| 4 | Where did revenue come from outside the UK? | Geographic view excluding the UK |

## How to interpret the views

The calculated field `[UnitPrice] * [Quantity]` gives revenue per line item. Tableau sums this field for each month, country or customer. The workbook keeps quantities of at least one and unit prices of at least 0.0001. Returns are therefore excluded, so the measure represents gross sales rather than revenue net of returns.

The country comparison puts units alongside revenue. A market with high volume and lower revenue per unit may warrant a different product mix than a market with fewer, higher-value sales. The customer view excludes missing IDs.
