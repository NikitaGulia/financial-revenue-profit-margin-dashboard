# Data model & analysis notes

## Grain
`data/sample.csv` contains one row per month × department × account. Revenue, expense, profit and budget are monthly aggregated facts. Keep actuals and budget at the same grain before comparing.

## Star schema
Create `FactFinance` with MonthKey, DepartmentKey, AccountKey, Revenue, Expense, Profit and Budget. Add `DimDate`, `DimDepartment` and `DimAccount`; each dimension has a unique key and a one-to-many, single-direction relationship into the fact. Mark `DimDate[Date]` as the date table for YTD calculations. Measures are in `dax/measures.dax`.

## Interpretation
Margin is weighted: total profit divided by total revenue. Revenue variance is actual revenue less the sample budget. Figures are generated for demonstration and are not forecasts, actual financial statements or investment advice.
