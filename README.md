Retail Sales Performance Analysis

I made this project to practise the full job of a data analyst in one place, from messy data to a finished dashboard. I did it all in Excel.

I didn't have real company data, so I generated a fake retail dataset of 1,000 orders covering 2024 and 2025. I built the problems in on purpose: about 20 duplicate orders, around 30 blank cells in Quantity and Region, regions typed as "north", "NORTH" and " North ", and 5 prices that were clearly typing mistakes. I wanted to practise on the kind of mess I'd see in a real job.

The cleaning took longer than I expected, and it taught me the most. Removing duplicates was simple. The harder part was deciding what to do with the blanks. For blank Quantity I removed the rows, because filling in a guess would mean making up sales. For blank Region I could look up the customer's region from their other orders, so I filled it that way. I wrote down every decision and the reason in a Cleaning_Log sheet. I also flagged the 5 price outliers and left them out of the analysis instead of correcting them, since I couldn't know what the real price was.

After cleaning, I answered seven questions using SUMIFS, COUNTIFS, AVERAGEIFS, INDEX/MATCH and IF. They covered yearly revenue and profit, the monthly trend, top and bottom products, best and worst region, top customers, average order value by payment method, and whether bigger discounts reduce profit. I added small check cells that confirm the totals add up across tables.

The dashboard has four KPI cards, a monthly trend line, a revenue-by-region bar chart and a category donut chart. There are dropdown filters for year, region and category.

The result I found most interesting was the discount one. Orders with a 20 to 30 percent discount made a slightly negative margin, and 46 of 118 of them lost money. Revenue grew a lot from 2024 to 2025, but margin dropped a little, so the business was selling more and keeping less of each sale.
