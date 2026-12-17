# Sales Performance Dashboard (Excel)

![Dashboard](Project%20Cover.png)

An end-to-end sales analysis built in Excel: data cleaning, 27 business questions, an interactive dashboard with filters, and written insights.

**Period:** July 2005 – July 2008  |  **Orders:** 27,659  |  **Customers:** 18,484  |  **Revenue:** $969.0M  |  **Profit:** $331.6M

## Files

| File | What it is |
|------|------------|
| `Sales Dashboard Project.xlsx` | The full project: dashboard, filters, insights, one sheet per group of questions, cleaned data |
| `Project Cover.png` | Dashboard image |
| `Project Questions.md` | The 27 questions |
| `Data_Source_1.xlsx` | The original data |

## Workbook sheets

| Sheet | Content |
|-------|---------|
| `Dashboard` | One-page dashboard: KPIs, quarterly trend, region, category, sales reason, gender, key insights |
| `Insights` | 13 findings with the question each one comes from |
| `Filters` | Filters for Year, Region, Category, Supervisor and Gender, plus KPIs (Q1–Q10) and the quarterly table (Q11) |
| `Q12-Q15`, `Q16-Q20`, `Q21-Q27` | Each question with its table and chart |
| `Data` | Cleaned sales table (one row per order line) |
| `Products`, `Customers`, `Salespersons`, `Price`, `Cost`, `Reasons` | The original tables, cleaned and kept separate |

**How to use the filters:** open the `Filters` sheet, click a yellow cell and pick a value. The KPIs, the quarterly table and the `Dashboard` cards update.

## Method

- **Revenue** = quantity × unit price for the month of the order (from the `Price` table). **Cost** is calculated the same way from the `Cost` table. **Profit** = Revenue − Cost.
- **Orders** are counted as distinct sales order numbers. **Customers** are distinct customer keys.
- Customer age is measured at 31 July 2008, the last order date.
- The prices and costs tables were turned from month columns into lookups by month.

## Answers

| # | Question | Answer |
|---|----------|--------|
| 1 | Total Revenue | $969.0M |
| 2 | Total Profit | $331.6M |
| 3 | Total Cost | $637.4M |
| 4 | Total Quantity | 1,469,602 |
| 5 | Orders | 27,659 |
| 6 | Customers | 18,484 |
| 7 | Revenue per day | $859.8K |
| 8 | Profit per day | $294.2K |
| 9 | Orders per day | 24.5 |
| 10 | Average Order Value | $35,034 |
| 11 | Revenue and Profit % by quarter | Margin is 33.3% in most quarters and about 41% in Q4 of 2005, 2006 and 2007. 2008-Q1 is the biggest quarter at $496M |
| 12 | Revenue by Region | United States $337.2M, Australia $209.6M, Canada $133.5M, United Kingdom $109.1M, France $92.1M, Germany $87.5M |
| 13 | Revenue by Category | Accessories $616.2M (64%), Bikes $252.3M (26%), Clothing $100.5M (10%) |
| 14 | Revenue by Sales Reason | Price $815.5M (84%), Manufacturer $47.0M, Review $38.8M, On Promotion $32.9M, Television $25.6M, Magazine $9.1M |
| 15 | Revenue by Salesperson | Rabia Silva $209.6M is first; three salespeople bring under $0.6M each |
| 16 | Cost vs Profit by Sub-category | Almost perfectly linear (correlation ≈ 1.00), margin about 33–35% in every sub-category |
| 17 | Top 10 customers by Profit | Julia Williams $2.7M, Alvin Lin $1.3M, Lacey Wang $1.3M (full list in the workbook) |
| 18 | Revenue by Gender | Female $498.8M (51.5%), Male $470.2M (48.5%) |
| 19 | Revenue by Education | Partial College $280.5M, Bachelors $274.5M, Graduate Degree $171.4M, High School $162.6M, Partial High School $80.0M |
| 20 | Revenue by Age group | 40-49 $313.8M, 30-39 $271.1M, 50-59 $221.5M, 60+ $123.5M, under 30 $39.1M |
| 21 | Top 2 colors per Sales Reason | Price: Black, Yellow. Manufacturer: Yellow, Black. Review: Yellow, Black. On Promotion: Black, Yellow. Magazine: Black, Yellow. Television: Yellow, Blue |
| 22 | Top 3 reasons per Gender | Female: Price, Manufacturer, Review. Male: Price, Manufacturer, Review |
| 23 | Top 7 states by shipping time | Every order ships in exactly 7 days and the data has no state column, so a ranking is not possible. Shown by Region instead |
| 24 | Slicers | Dropdown filters for Year, Region, Category, Supervisor and Gender on the `Filters` sheet |
| 25 | 3 products to stop selling | Long-Sleeve Logo Jersey in sizes S, XL and M. They earn the least profit of all products still on sale (under 0.1% of total profit each) |
| 26 | Best chart per answer | Combo chart for trends, bars for rankings, donuts for shares of three or fewer parts, scatter for cost vs profit |
| 27 | Best quarter for the 10 most profitable products | 2008-Q1 for all 10 products |

## Key insights

- 84% of revenue comes from customers who buy because of price.
- Accessories bring 64% of revenue.
- 2008-Q1 alone brings 51% of all revenue.
- The United States brings 35% of revenue.
- Customers aged 40-49 spend the most; under-30 customers bring only 4%.

## Notes

- The Excel filters are dropdown cells, not native Slicers. Native Slicers need a PivotTable.
- The customer count on the dashboard does not change with the filters.
