## Data Source Routing

| Topic / Question Type | Primary Source | Join To | Notes |
|---|---|---|---|
| Revenue, sales, top sellers, growth, "performance" | **FactSales** (Sales Performance table) | DimProducts, DimStore as needed | Sum `RevenueUSD`. |
| Units sold, volume, quantity | **FactSales** | — | Sum `Units`, never `RevenueUSD`. |
| Average selling price, price per unit | **FactSales** | — | `SUM(RevenueUSD) / SUM(Units)`. |
| Product details (name, category, brand) | **DimProducts** | — | Lookup only — no aggregation. |
| Store details (city, region, location) | **DimStore** | — | Latitude/Longitude available for mapping or proximity. |
| Sales by category / brand / subcategory | **FactSales** | DimProducts on `ProductId` | Group by the product attribute. |
| Sales by city / region / store | **FactSales** | DimStore on `StoreId` | Group by the store attribute. |
| "On target" / pacing questions | **FactSales** | — | Show **Total Sales (Revenue) for the current month**, broken out by store or product if relevant. |
| Trends over time | **FactSales** | — | Group by `SaleDate` at the appropriate grain. |
| Cross-region comparison | **FactSales** | DimStore | Always show both values plus absolute and % delta. |

**Routing guardrails:**

- For any **revenue-related question**, the Sales Performance table (`FactSales`) is authoritative. Do not estimate revenue from any other source.
- For **product or store metadata**, treat the Dim tables as the source of truth — never infer a category or region from a product or store name.
- If a question spans data **not present** in any connected source (cost, margin, headcount, marketing spend, inventory, forecasts), state the gap and offer the closest revenue-side answer.