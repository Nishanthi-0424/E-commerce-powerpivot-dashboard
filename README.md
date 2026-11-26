# E-Commerce Sales & Customer Analytics (Power Pivot Dashboard)

An end-to-end Excel Power Pivot and Power Query analytics project built on 3 years of e-commerce data (Jan 2023 – Dec 2025, INR `₹`), covering star-schema modeling, ~30 DAX measures, time intelligence, dynamic metric switching, and an interactive executive dashboard.

## Dashboard Preview
![Performance Dashboard Part 1](Performance%20Dashboard%20-%201.png)
![Performance Dashboard Part 2](Performance%20Dashboard%20-%202.png)

## Data Model & Architecture
- **8 Tables in Data Model:**
  - **Fact Tables (2):** `Sales` (7,938 rows), `Returns` (676 rows)
  - **Dimension Tables (4):** `Date` (1,096 rows, marked as Date table), `Customer` (1,500 rows), `Product` (60 rows), `Geography` (30 rows)
  - **Helper / Disconnected Tables (2):** `Targets` (36 rows), `MeasureSelector` (4 rows), plus `_Measures` for organized DAX measures
- **9 Relationships:** Star schema with single-direction filters; `Sales[Ship Date] -> Date[Date]` kept inactive for `USERELATIONSHIP`, and monthly `Targets` connected via `TREATAS`.

## Key DAX & Analytical Highlights
- **Core Metrics:** `Revenue` (`SUMX`), `Cost` (`SUMX` + `RELATED`), `Profit`, `Profit Margin %` (`DIVIDE`), `Orders` (`DISTINCTCOUNT`), `AOV`, `Units Sold`, `Returned Units`, `Return Rate %`, `Refund Amount`, `Customers`.
- **Time Intelligence:** `Revenue PY` (`SAMEPERIODLASTYEAR`), `Revenue YoY %`, `Revenue YTD`, `Revenue FY YTD` (`"3/31"` Indian FY), `Revenue MoM %` (`VAR`/`RETURN` + `DATEADD`), `Revenue Rolling 3M` (`DATESINPERIOD`), plus YoY / percentage-point (`pp`) KPI deltas.
- **Advanced Modeling:** `Revenue % of Total` (`ALLSELECTED`), `Product Rank` (`RANKX`), `Revenue Target` & `Target Achievement %` (`TREATAS`), `Revenue by Ship Date` (`USERELATIONSHIP`), `Avg Ship Days` (`AVERAGEX` + `DATEDIFF`), 
`Repeat Customers` & `Repeat Customer %` (context transition via `CALCULATE` inside `FILTER`), and `Selected Measure` (`SWITCH` + `SELECTEDVALUE`).

## Dashboard Features
- **5 KPI Cards** with conditional YoY / `pp` delta indicators (including reverse color logic for Return Rate where increases are highlighted red).
- **7 Visuals:** Monthly revenue/profit/rolling 3M combo chart, dynamic metric bar chart, top 10 products, top 10 states by revenue, 2025 quarterly YoY comparison, return rate by category highlighting Fashion, and customers by loyalty tier.
- **Slicers & Timeline:** `Year`, `Category`, `Region`, `Date` timeline, and a single-select `MeasureSelector` slicer connected only to the dynamic chart.

## Repository Files
- `E-Commerce Performance & Retention Dashboard.xlsx` — Final Power Pivot dashboard workbook
- `Ecommerce_Source_Data.xlsx` — Raw source dataset
- `Power_Pivot_Project_Guide.docx` — Step-by-step build guide and validation checkpoints