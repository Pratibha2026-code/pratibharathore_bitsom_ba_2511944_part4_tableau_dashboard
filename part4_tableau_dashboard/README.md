# Executive Sales Dashboard – Tableau Submission

## Business Problem Summary

The retail leadership team requires an executive-level dashboard to monitor and act on sales performance across regions, product categories, customer segments, shipping modes, discount strategies, and return patterns. The goal is to surface both risks (declining profitability, high returns, discount over-use) and opportunities (high-growth categories, top regions, effective campaign channels) in a single, decision-ready view.

---

## Dataset Description

**File:** `data/dashboard_sales_data.xlsx`  
**Records:** 4,200 orders  
**Date Range:** January 2024 – December 2025  
**Fields (20 columns):**

| Field | Type | Description |
|---|---|---|
| order_id | Text | Unique order identifier |
| order_date | Date | Date the order was placed |
| ship_date | Date | Date the order was shipped |
| customer_id | Text | Unique customer identifier |
| customer_segment | Text | Consumer, Corporate, Home Office |
| region | Text | North, South, East, West |
| state | Text | Indian state |
| city | Text | City of delivery |
| category | Text | Furniture, Office Supplies, Technology |
| sub_category | Text | 13 sub-categories (Chairs, Phones, Copiers, etc.) |
| product_name | Text | Product name |
| ship_mode | Text | Same Day, First Class, Second Class, Standard Class |
| sales | Decimal | Order revenue in INR |
| quantity | Integer | Units ordered |
| discount | Decimal | Discount rate (0 to 0.35) |
| profit | Decimal | Profit in INR (can be negative) |
| return_flag | Integer | 1 = returned, 0 = not returned |
| delivery_days | Integer | Days from order to delivery (0–9) |
| customer_rating | Decimal | Customer satisfaction rating (1–5) |
| campaign_channel | Text | Organic, Paid, Email, Social, Referral |

**Assumptions:**
- `order_date` and `ship_date` are stored as proper date fields in Excel.
- `delivery_days` is the difference between ship_date and order_date; 0 means Same Day.
- `return_flag = 1` indicates a returned order.
- `customer_rating` has 32 null values; these are excluded from rating-based analysis.
- `campaign_channel` has 24 null values; these are excluded from channel analysis.
- All monetary values are in Indian Rupees (INR).

---

## Tableau Workbook Description

**File:** `tableau/executive_dashboard.twbx`

The packaged workbook contains:
- **1 Executive Dashboard** with 7 views, 3 KPI cards, and 3+ interactive filters
- **7 individual worksheets** (one per required view)
- All calculated fields and parameters embedded in the workbook

---

## Calculated Fields Created

| Calculated Field | Formula | Purpose |
|---|---|---|
| Profit Margin | `SUM([Profit]) / SUM([Sales])` | Measures profitability as a percentage of sales |
| Cost | `SUM([Sales]) - SUM([Profit])` | Estimates cost of goods sold per order/segment |
| Average Order Value | `SUM([Sales]) / COUNTD([Order Id])` | Revenue per unique order; reveals basket size |
| Return Rate | `SUM([Return Flag]) / COUNT([Order Id])` | Proportion of orders returned |
| Shipping Delay Bucket | `IF [Delivery Days] = 0 THEN "Same Day" ELSEIF [Delivery Days] <= 2 THEN "Fast (1-2 days)" ELSEIF [Delivery Days] <= 4 THEN "Standard (3-4 days)" ELSEIF [Delivery Days] <= 6 THEN "Slow (5-6 days)" ELSE "Very Slow (7+ days)" END` | Groups delivery speed into meaningful buckets |
| Discount Band | `IF [Discount] = 0 THEN "No Discount" ELSEIF [Discount] <= 0.10 THEN "Low (1-10%)" ELSEIF [Discount] <= 0.20 THEN "Medium (11-20%)" ELSEIF [Discount] <= 0.30 THEN "High (21-30%)" ELSE "Very High (31%+)" END` | Categorises discount levels for impact analysis |
| Profit Loss Flag | `IF [Profit] < 0 THEN "Loss" ELSE "Profit" END` | Quickly identifies loss-making orders |

---

## Dashboard Components

### KPI Cards (3)
1. **Total Sales** – ₹217 Cr aggregate revenue
2. **Overall Profit Margin** – 15.3% net margin
3. **Return Rate** – 4.5% of all orders returned

### Charts / Views (7)
1. **Sales Trend View** – Monthly line chart (2024–2025) with year-over-year overlay
2. **Regional Performance View** – State-level filled map + regional bar chart
3. **Category Profitability View** – Side-by-side bar chart for category and sub-category profit margins
4. **Customer Segment View** – Grouped bar chart comparing sales, profit, and return rate by segment
5. **Shipping Performance View** – Bar chart showing average delivery days and profit by ship mode with delay bucket breakdown
6. **Discount vs Profit View** – Scatter plot (Discount % vs Profit) with discount band color coding
7. **Return Analysis View** – Highlight table showing return rates by category and segment

---

## Filters and Interactions Used

**Dashboard Filters (visible to users):**
1. Region – Filter all charts by North / South / East / West
2. Category – Filter by Furniture / Office Supplies / Technology
3. Customer Segment – Filter by Consumer / Corporate / Home Office
4. Order Date – Date range picker (2024–2025)
5. Ship Mode – Filter by shipping method

**Actions / Interactions:**
- Click on a Region bar → filters the map and all other views to that region
- Click on a Category in the profitability view → drills into sub-categories
- Hover tooltips on all charts showing key metrics

---

## Key Business Insights

1. **Technology drives 71% of total profit** (₹28 Cr out of ₹33 Cr) despite being only 71% of total sales by value — highest margin category.
2. **South region leads in sales** (₹64.7 Cr, 29.8% of total) and also leads in profit (₹10 Cr).
3. **High discounts (30%+) reduce average profit by 69%** — average profit drops from ₹8,783 at normal discounts to ₹2,729 at 30%+ discounts.
4. **Furniture has the highest return rate** (7.7%) vs Technology (3.0%) — a significant quality or expectation gap.
5. **Home Office segment has the highest return rate** (5.7%) compared to Consumer (3.9%) and Corporate (4.0%).
6. **Standard Class shipping averages 4.7 delivery days** — slowest mode — yet is the most used, indicating a cost vs speed trade-off.
7. **Organic channel generates 41% of total sales** (₹88.8 Cr) — the most effective acquisition channel.
8. **Bookcases and Tables are profitable overall**, but individual high-discount orders within these sub-categories drive losses.

---

## Dashboard Story Summary

The business is growing — 2025 sales (₹110.8 Cr) outpaced 2024 (₹106.2 Cr) by 4.3%. Technology is the backbone of profitability, while Furniture shows structural risk through high return rates and discount-driven losses. The South region is the strongest market; the East region shows untapped potential. Discount strategy needs urgent review — orders with 30%+ discounts are nearly profit-neutral. Immediate priorities: reduce Furniture return rates, cap discounts at 20%, and double down on the Organic channel.

---

## Assumptions and Limitations

- Discount is assumed to be a flat rate applied to the entire order.
- `delivery_days = 0` is treated as Same Day delivery (not a data error).
- No customer lifetime value calculation is possible without transaction history beyond the dataset.
- Campaign channel attribution is last-touch only (24 orders have no channel data).
- The dataset covers 2 years (2024–2025); longer trends cannot be assessed.
- Geographic analysis is at state level; city-level granularity may be too sparse for statistical significance.

---

## Screenshots Included

| File | Description |
|---|---|
| `screenshots/full_dashboard.png` | Complete executive dashboard with all 7 views |
| `screenshots/sales_trend_view.png` | Monthly sales trend line chart (2024–2025) |
| `screenshots/regional_performance_view.png` | Regional map and bar chart |
| `screenshots/category_profitability_view.png` | Category and sub-category profit bars |
| `screenshots/filter_interaction_view.png` | Dashboard with filters applied (e.g., South region, Technology) |

---

## Output Files

| File | Description |
|---|---|
| `outputs/business_insights.md` | 8 detailed business insights with evidence and actions |
| `outputs/dashboard_story.md` | Executive narrative connecting all dashboard views |
| `outputs/chart_selection_justification.md` | Rationale for each chart type used |
