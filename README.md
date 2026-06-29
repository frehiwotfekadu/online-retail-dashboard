# Online Retail Performance Dashboard
### Power BI | DAX | RFM Segmentation | Dimensional Modelling | 824K Records

---

## Project Overview

A three-page interactive Business Intelligence dashboard analysing two years of transactional data (December 2009 – December 2011) from a UK-based online retailer. The dataset contains 824,293 records across 8 variables including products, quantities, unit prices, customer IDs, and geographic markets.

The dashboard was built end-to-end: raw data → Power Query transformation → dimensional data model → DAX measures → interactive visualisations → business interpretation. It is structured around three analytical layers, moving from executive summary to customer segmentation to product-level inventory insights.

**Key output:** Key output: £16.6M total revenue analysed across 6K customers, 45K orders, and 37 countries. The most actionable finding: Loyal Customers generated £6.9M, 41% of total revenue, despite not being the highest-frequency segment. That result challenged my initial assumption that purchase frequency determines business value, and reframed the retention question entirely: the business's most valuable asset wasn't its most active customers, it was its most consistent ones.

---

## Dashboard Pages

### Page 1 — Executive Sales Overview

![Executive Sales Overview](screenshots/Executive_summary_Final_Unfiltered.png)

The entry point for executive stakeholders. Four KPI cards surface the headline metrics (Total Revenue, Total Customers, Average Order Value, Total Orders) with a revenue trend indicator showing 88.7% growth over the period.

**Design decisions:**
- Revenue trend chart uses dual encoding: monthly total revenue (line) + cumulative running total (secondary line), allowing the viewer to see both volatility and overall trajectory in one visual
- Top Revenue Markets uses a horizontal bar chart rather than a map because the data is heavily UK-dominated (88% of revenue from one country); a map would visually misrepresent the distribution
- Top 10 Products table includes both Units Sold and Revenue columns deliberately, rank by revenue ≠ rank by volume, and that divergence is strategically meaningful for inventory decisions
- Product rank 5 has no description, flagging a data quality issue (blank StockCode description) visible to the analyst without a separate data quality report

---

### Page 2 — Customer Behaviour & Segmentation

![Customer Behaviour & Segmentation](screenshots/Customer_Insights_Final_Unfiltered.png)

The analytical centrepiece of the dashboard. This page implements a full **RFM (Recency, Frequency, Monetary) segmentation model** built entirely in DAX, not a pre-built Power BI feature.

**How the RFM model works:**

Each customer receives three scores calculated from the transaction data:
- **Recency (R):** Days since last purchase,lower is better
- **Frequency (F):** Number of distinct orders placed
- **Monetary (M):** Total revenue generated

Each dimension is ranked and scored, then customers are classified into four segments:
- **Champions** — high recency, high frequency, high value
- **Loyal Customers** — consistent purchasers, strong monetary value
- **Potential Customers** — recent but lower frequency/value
- **At Risk** — previously active, now lapsing

**Key DAX measures powering this page:**

```dax
-- Recency score per customer
Avg Recency (Days) = AVERAGEX(VALUES('Customer'[Customer ID]), [Recency])

-- Frequency score
Avg Frequency (Orders) = AVERAGEX(VALUES('Customer'[Customer ID]), [Frequency])

-- Monetary / CLV
Avg Lifetime Value (CLV) = AVERAGEX(VALUES('Customer'[Customer ID]), [Total Revenue])
```

**What the RFM scatter plot reveals:**

The Customer Engagement Segments chart plots Recency (x-axis) against Frequency (y-axis), with bubble size representing monetary value. Champions cluster in the top-left quadrant (high frequency, low recency = recent activity). At-Risk customers drift rightward as recency increases. This is not decorative, it identifies which customers need re-engagement campaigns versus which need retention investment.

**Key finding:** Key finding: Loyal Customers generate £6.9M (41% of revenue) despite not being the highest-frequency segment. Champions, despite higher activity, generate £4.2M. This is the kind of result that looks wrong until you sit with it: frequency and value are not the same thing, and optimising for one at the expense of the other is a resource allocation error. In a clinical context I'm trained to distinguish between a high-frequency signal and a high-stakes signal. This dataset made the same distinction visible in revenue terms. Retention investment should follow value concentration, not transaction count.

**Revenue Driver Analysis (decomposition tree):** The bottom-right panel allows drill-down by Customer Segment → Country, revealing that UK Champions account for the dominant revenue pathway. This visual was chosen over a standard pivot table because it exposes hierarchical contribution interactively rather than requiring the analyst to pivot manually.

---

### Page 3 — Product Performance & Inventory Insights

![Product Performance & Inventory Insights](screenshots/Product_and_Inventory_Final_Unfiltered.png)

Three KPIs anchor the page: 11M Gross Units Sold, 4.5% Return Rate, and £1.1M Revenue Lost to Returns. The return rate metric required negative-quantity detection in DAX:

```dax
Return Rate = 
DIVIDE(
    CALCULATE(COUNTROWS('Sales'), 'Sales'[Quantity] < 0),
    COUNTROWS('Sales')
)
```

**Pareto Analysis — Revenue Concentration by Product:**

![Pareto Analysis](screenshots/Pareto_Analysis_unfiltered.png)

The Pareto chart uses a dual-axis combination visual: Total Revenue bars (left axis) with a cumulative Revenue % line (right axis). The 80% threshold line is marked, confirming that a small number of SKUs generate the majority of revenue, consistent with the Pareto principle.

This required two custom DAX measures:

```dax
-- Cumulative revenue percentage ordered by product revenue rank
Pareto % = 
DIVIDE(
    CALCULATE([Total Revenue], 
        FILTER(ALL('Products'), 
            [Product Revenue] >= MAX([Product Revenue]))),
    CALCULATE([Total Revenue], ALL('Products'))
)

-- Dynamic 80% reference line
Pareto 80% = 0.8
```

**Monthly Revenue by Customer Segment (stacked bar):** Shows how segment composition changes month-over-month. The growth in Potential Customers (grey) from mid-2010 onward signals successful new customer acquisition, while the stability of the Loyal Customer base (green) confirms retention. This is a different insight from total revenue alone, it reveals *who* is driving growth, not just *that* growth is occurring.

---

## Data Model

![Data Model](screenshots/Data model showing Date Table integration.png)

The model follows a **star schema** with four tables and a separate measures table:

| Table | Role | Key decision |
|---|---|---|
| `RetailData` | Fact table | All transactional records |
| `DateTable` | Date dimension | Created manually to enable time intelligence |
| `Customer` | Customer dimension | Built from RFM scoring; separated from fact table to allow customer-level aggregation independently of transaction grain |
| `Products` | Product dimension | Separated to enable product-rank calculations without row-context conflicts |
| `_Measures` | Measure table | All DAX measures isolated in a dedicated table for maintainability |

**Why a separate DateTable matters:** Power BI's native date hierarchy is unreliable for time intelligence functions (`DATESYTD`, `PREVIOUSMONTH`, `DATEADD`). A manually created DateTable with explicit `MonthKey`, `Quarter`, `Year`, and `Year Hierarchy` columns ensures consistent behaviour across all time-based calculations, including the cumulative revenue running total on Page 1.

**Why a separate Customer table:** RFM scoring operates at customer grain (one row per customer), while the fact table operates at transaction grain (one row per line item). Keeping them separate avoids aggregation errors and allows customer-level measures to filter correctly across all visuals without context conflicts.

---

## Key DAX Measures

Full measure library in the `_Measures` table. Selected measures with rationale:

```dax
-- Total Revenue (explicit measure to ensure filter context is respected)
Total Revenue = SUMX('RetailData', 'RetailData'[Quantity] * 'RetailData'[Price])

-- Average Order Value (distinct invoice count avoids double-counting multi-line orders)
AOV = DIVIDE([Total Revenue], DISTINCTCOUNT('RetailData'[Invoice]))

-- Cumulative Revenue (running total for trend line on Executive page)
Cumulative Revenue = 
CALCULATE([Total Revenue], 
    FILTER(ALLSELECTED('DateTable'), 
        'DateTable'[Date] <= MAX('DateTable'[Date])))

-- Dynamic Title (page title updates based on active filter state)
Dynamic Title = 
"Online Retail Performance Dashboard | " & 
SELECTEDVALUE('DateTable'[Year], "All Years")

-- Revenue Arrow (conditional indicator for KPI card direction)
Revenue Arrow = IF([Revenue Change] > 0, "▲", "▼")
```

---

## Data Preparation

Raw data required the following transformations in Power Query before modelling:

- **Negative quantity records:** Retained as returns (used in Return Rate calculation) rather than removed, removing them would understate return rate and distort revenue figures
- **Missing Customer IDs:** Records with null Customer IDs represent guest transactions; excluded from RFM segmentation but retained in revenue totals
- **December 2011:** Partial month data excluded from trend analysis to avoid a misleading drop, the revenue fall visible at the end of the trend line reflects data truncation, not a genuine decline
- **Date field structuring:** InvoiceDate split into `InvoiceDate` (datetime) and `InvoiceDate_DateOnly` (date) to support both time-of-day analysis and date-level joining to the DateTable

---

## Design Decisions

**Colour palette:** Navy (#1F3864) primary with teal accent (#2E75B6) and gold highlight (#FFC000) for At-Risk segment flagging. Colour-blind safe, no red/green encoding for positive/negative KPIs. Status direction encoded through `▲`/`▼` arrow symbols and colour independently (redundant encoding per WCAG 2.1).

**Three-page hierarchy:** Deliberate information architecture, executive summary → customer analysis → product analysis. Each page can be read independently but builds on the previous. Avoids the common BI failure of putting everything on one dashboard page where cognitive load prevents insight extraction.

**Filters:** Year/Month, Country, and Customer Type slicers are consistent across all three pages and cross-filter all visuals simultaneously. A user filtering to "Netherlands, 2011" gets a coherent view of that market's customer segmentation, product performance, and revenue trends without switching context.

---

## Limitations and What I Would Do Next

**Descriptive analytics only.** The dashboard answers "what happened" and "who drove it", it does not forecast. Integrating Power BI's native forecasting or a Python/R predictive model via the analytics pane would extend this to "what is likely to happen next."

**No marketing attribution.** Revenue peaks in November are visible but unexplained, external data (campaign spend, promotional calendar, competitor activity) would be needed to move from descriptive to diagnostic analytics on seasonality.

**RFM thresholds are business-defined, not modelled.** The Champion/Loyal/Potential/At-Risk segment boundaries were set manually. A k-means clustering approach (implementable in Python and importable into Power BI) would produce data-driven segment boundaries rather than analyst-defined ones.

**Return rate by product is absent.** The 4.5% overall return rate is visible, but which SKUs drive returns is not surfaced. Adding a return rate by product visual would allow inventory decisions to account for net revenue (gross revenue minus returns) rather than gross revenue alone.

---

## Tools and Technologies

- **Power BI Desktop** — data modelling, DAX, visualisation
- **Power Query (M language)** — data transformation and preparation
- **DAX** — calculated measures, RFM scoring, Pareto analysis, time intelligence
- **Dataset:** UCI Online Retail Dataset (Chen et al., 2012) — 824,293 records, UK-based online retailer, December 2009 – December 2011

---

## Repository Structure

```text
├── OnlineRetailDashboard.pbix       # Power BI file (full model + dashboard)
├── online_retail.xlsx               # Source dataset
├── screenshots/
│   ├── Executive_summary_Final_Unfiltered.png
│   ├── Customer_Insights_Final_Unfiltered.png
│   ├── Product_and_Inventory_Final_Unfiltered.png
│   ├── Pareto_Analysis_unfiltered.png
│   └── Data_model_showing_Date_Table_integration.png
└── README.md                        # This file
```

---

## References

Chen, D. (2015). Online Retail [Dataset]. UCI Machine Learning Repository. 
https://doi.org/10.24432/C5BW33 
Kimball, R. and Ross, M. (2013). *The Data Warehouse Toolkit: The Definitive Guide
to Dimensional Modeling* (3rd ed.). Wiley. ISBN: 978-1118530801
https://www.wiley.com/en-us/The+Data+Warehouse+Toolkit%3A+The+Definitive+Guide+to+Dimensional+Modeling%2C+3rd+Edition-p-9781118530801

Few, S. (2013). *Information Dashboard Design: Displaying Data for At-a-Glance
Monitoring* (2nd ed.). Analytics Press. ISBN: 978-1938377006
https://www.amazon.com/Information-Dashboard-Design-At-Glance/dp/1938377001

Tufte, E. R. (2001). *The Visual Display of Quantitative Information* (2nd ed.).
Graphics Press. ISBN: 978-0961392147
https://www.edwardtufte.com/book/the-visual-display-of-quantitative-information/

Knaflic, C. N. (2015). *Storytelling with Data: A Data Visualization Guide for
Business Professionals*. Wiley. ISBN: 978-1119002253
https://www.storytellingwithdata.com/books
