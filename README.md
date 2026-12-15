# Marketing-Sales
interactive Power BI dashboard analyzing supermarket sales by branch, city, gender, product line, and month.
# Supermarket Sales Dashboard (Power BI)

An interactive one-page Power BI report built for a data visualization lecture (`datavz_lec.pbix`). It explores supermarket sales by branch, city, gender, product line, and month, using a single flat data table.

## What's in the dashboard

The report has one page (16:9, 1280 x 720) with 10 visuals:

| Visual | Fields used | What it shows |
|---|---|---|
| Card | Sum of **gross income** | Total gross income |
| Card | Sum of **Total** | Total sales (including tax) |
| Card | Sum of **cogs** | Total cost of goods sold |
| Pie chart | **Branch** by Sum of Total | Share of sales per branch |
| Column chart | **Gender** by Sum of Total, split by **City** | Sales by gender, broken down by city |
| Treemap | **Product line** by Sum of Total | Relative size of each product line |
| Clustered bar chart | **Product line** by Sum of gross income | Gross income per product line |
| Line chart | **Product line**, Sum of Total (primary axis) and Sum of Rating (secondary axis) | Sales and customer rating compared across product lines |
| Slicer | **Date** (Month, from the date hierarchy) | Filters the whole page by month |
| Back button | — | Navigation button (back arrow) |

All visuals are cross-filtered, so selecting a month, branch, or product line updates the others.

## Data

- **Source table:** `supermarket_sales - Sheet1` (the only table in the model, with no relationships).
- **Fields used in the report:** `Branch`, `City`, `Gender`, `Product line`, `Date`, `Total`, `cogs`, `gross income`, `Rating`.
- The file name and these column names match the public Kaggle *Supermarket Sales* dataset, which also has invoice, customer type, unit price, quantity, tax, time, payment, and gross margin columns. The data is stored inside the `.pbix`, so you do not need the original spreadsheet to open the report.

