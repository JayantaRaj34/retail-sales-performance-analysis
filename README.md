# Retail Sales Performance Analysis (Excel)

An end-to-end data analytics project in Excel: messy synthetic retail data → cleaning → analysis → dashboard → business recommendations.

> **Data note:** the dataset is **synthetic** (generated with a Python script, seeded for reproducibility). It is built to behave like retail data, but the findings describe this practice dataset, not a real company.

## Business question

Where does a retail business make and lose money across regions, categories, products, customers and discount levels, and what should it change?

## Workbook structure

| Sheet | What it contains |
|---|---|
| `Raw_Data` | 1,000 deliberately messy order rows (Jan 2024 – Dec 2025). Never edited. |
| `Cleaned_Data` | 965 cleaned rows. Text fixes, region fill and calculated columns are all formulas that read from `Raw_Data`. |
| `Cleaning_Log` | Every problem found, live count, action taken, and the reason for the choice. Includes a row-count reconciliation. |
| `Analysis` | Seven business questions answered with SUMIFS, COUNTIFS, AVERAGEIFS, INDEX/MATCH, RANK and IF, plus a category table and reconciliation checks. |
| `Dashboard` | 4 KPI cards, monthly trend line chart (2024 vs 2025), revenue-by-region bar chart, category donut chart, and dropdown filters for Year, Region and Category. |
| `Insights` | 5 findings and 3 recommendations. Each sentence is built by a formula from the Analysis sheet, so the numbers stay live. |
| `Lookups` | Customer table, product list prices, payment-method list and the outlier-rule settings. |

## Data problems injected and how each was handled

| Problem | Count | Treatment |
|---|---|---|
| Exact duplicate orders | 20 | Removed (first occurrence kept) |
| Blank Quantity | 15 | Rows removed (guessing would invent sales) |
| Blank Region | 15 | Filled from the same customer's region in other rows |
| Inconsistent text (Region, Category, Payment, Customer name, Customer ID) | many | `TRIM`, `PROPER`, and `MATCH` against an official list |
| Unit_Price outliers (10x / 0.1x typos) | 5 | Flagged, kept for audit, **excluded from analysis** |

Row reconciliation: 1,000 raw − 20 duplicates − 15 blank-Quantity rows = 965 cleaned rows; 960 after excluding the 5 flagged outliers.

## Key formulas used

- `Revenue = Quantity * Unit_Price * (1 - Discount_%/100)` (discount is stored as 0–30, so it is divided by 100)
- `Profit = Revenue - Quantity * Cost_Price`
- `SUMIFS`, `COUNTIFS`, `AVERAGEIFS` for every summary table
- `INDEX` + `MATCH` for lookups and Top/Bottom N tables (used instead of `XLOOKUP` so the file works in any Excel version)
- `RANK` + `COUNTIF` tie-breaker for unique ranks
- `IF` / `IFERROR` to guard against divide-by-zero and missing matches
- Named ranges (`cd_Revenue`, `cd_Year`, ...) so formulas read like sentences

## Headline results (from this synthetic dataset)

- Revenue ₹4.82M (2024) → ₹6.57M (2025), +36.3%; margin 18.4% → 16.5%.
- Electronics = 61% of revenue but 40% of profit (11.2% margin); Clothing has the best margin (36.3%).
- Discounts of 20–30% produced a −2.1% margin, and 46 of 118 such orders lost money.
- North is the most profitable region; West is the least; East has the lowest margin and slowest delivery.
- Top 10 customers = 35.2% of revenue; Q4 = 35.3% of revenue.

## How to use

1. Open `Retail_Sales_Performance_Analysis.xlsx` in Excel (desktop recommended).
2. Go to `Dashboard` and use the yellow dropdowns.
3. Compare `Raw_Data` with `Cleaned_Data` and read `Cleaning_Log` to see each decision.
4. Change the outlier multipliers on `Lookups` and watch the flags, analysis and dashboard update.

## Limitations (honest list)

- Synthetic data: relationships (such as discount depth vs margin) come from how the data was generated, so they show the method, not a real-world truth.
- Dropdown filters are formula-driven. They are not PivotTable slicers.
- Outlier rule uses assumed catalogue list prices, not real pricing history.
- Orders are one product per row, so "order value" equals row revenue.

## Possible next steps

- Add real PivotTables and slicers on top of `Cleaned_Data`.
- Rebuild the same analysis in SQL and Python (pandas) and compare results.
- Recreate the dashboard in Power BI.

## Skills demonstrated

Data cleaning · formula-driven analysis · named ranges · data validation · charting · reconciliation checks · business storytelling
