# Retail Sales & Supplier Risk Decision Support System (Power BI)

An interactive **Power BI Decision Support System (DSS)** designed to analyze multi-year retail sales performance (2020–2025), evaluate customer lifetime value (CLV), assess supplier reliability risks, and forecast future revenue.

## Key Business Insights
* **Strong Revenue Growth:** **18.65%** YoY sales growth, with **$30.76M** in total sales and **$33.83M** in projected adjusted sales under what-if growth modeling.
* **Category Drivers:** **Laptops** ($10.59M / 34.45%) and **Tablets** ($9.86M / 32.05%) drive two-thirds of total revenue, followed by **Accessories** ($5.39M / 17.52%) and **Phones** ($4.91M / 15.98%).
* **Customer & Pricing Dynamics:** Average Customer Lifetime Value (CLV) sits at **$4.89K**, while high-discount transactions account for **$17.26M** in sales.
* **Supply Chain Risk:** Supplier risk scores range from **0.00** (lowest risk, Supplier 1) to **0.80** (highest risk, Supplier 6), with an average portfolio risk of **0.34**.

## Dashboard Pages
1. **Executive KPI Overview** — Interactive Year, Discount Threshold, and What-If Sales Growth slicers, Supplier Risk Score table, Top 5 Products table, and KPI cards (YoY Sales Growth %, Adjusted Sales, Average CLV, High Discount Products).
2. **Product, Category & Forecast Analysis** — Top 10 best-selling products bar chart, revenue by category bar chart, and a 6-month predictive sales forecast with confidence interval shading.
3. **Category Revenue Share** — Donut chart breaking down total revenue share across Laptops, Tablets, Accessories, and Phones.
4. **Geographic Sales Map** — Azure Map visual highlighting sales hotspots across major U.S. cities (New York, Philadelphia, Chicago, Los Angeles, Dallas, Phoenix, San Antonio, and Houston).
5. **Sales Decomposition Tree** — Root-cause drill-down path: `Category -> ProductName -> Region -> Year -> MonthName`.

## Data Model (Star Schema)
Built with a single-direction **Star Schema** for optimal query performance and predictable DAX filtering:
* **Fact Table:** `Sales_Data` (`Date`, `Quantity`, `UnitPrice`, `DiscountApplied`, `NetRevenue`).
* **Dimension Tables:**
  * `Date` — Custom DAX calendar table (2,040 rows spanning 2020–2025) supporting YoY, quarterly, and monthly time intelligence.
  * `Customers` — Demographic and behavioral attributes for CLV and segmentation.
  * `Products` — Product categories, cost prices, and supplier links.
  * `Stores` — Store locations, opening dates, and regional attributes.
  * `Suppliers` — Supplier reliability scores for risk analysis.

## Notable DAX Measures
* **Financials:** `Total Sales`, `Total Cost`, `Gross Profit`, `Profit Margin`
* **Time Intelligence:** `YoY Sales Growth %` (`SAMEPERIODLASTYEAR`)
* **Customer Analytics:** `Customer CLV`, `Average CLV`
* **Dynamic Scenario Modeling:** `High Discount Products` (driven by a `DiscountThreshold` parameter)
* **Operations & Ranking:** `Supplier Risk Score`, `Top 5 Products Sales`

## Security: Row-Level Security (RLS)
Configured a `Region_Filter` role on the `Stores` table (`Region = "North"`) to restrict data visibility by region, verified using Power BI Desktop's **View as Roles** feature.

## How to Run This Project
1. Download the `.pbix` file from this repository.
2. Open it in **Power BI Desktop**.
3. Use the slicers on Page 1 to explore different years, discount thresholds, and growth scenarios.

