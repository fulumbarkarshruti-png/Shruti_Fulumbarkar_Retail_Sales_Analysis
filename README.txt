Project: Retail Sales and Margin Analysis
Tools: Python, Pandas, Excel
Input: retail-sales-raw.csv (synthetic sample data)
Steps: Loaded data, converted dates with errors='coerce', removed invalid rows,
calculated net sales and gross profit for non-returned rows only,
grouped by month and category.
Assumptions: Returned=1 means returned, quantity>0, prices are valid.
Limitations: Invalid dates excluded, no tax/discount data available.
Output: Retail_Sales_Analysis_Workbook.xlsx



