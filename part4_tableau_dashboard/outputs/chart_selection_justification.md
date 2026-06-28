# Chart Selection Justification – Executive Sales Dashboard

> This document explains the chart type chosen for each major view in the dashboard, the design principles applied, and the mistakes consciously avoided.

---

## Chart 1 – Sales Trend View: Line Chart (Monthly)

**Business Question Answered:**  
How are total sales and profit trending over time? Is the business growing month-over-month and year-over-year?

**Chart Type:** Dual-axis line chart with monthly granularity, year-over-year comparison overlay

**Why This Chart Type:**  
Time-series data with continuous change is best communicated with a line chart. Lines make it immediately obvious whether a metric is rising, falling, or cyclical. A bar chart could also work for monthly data, but lines allow two years to be overlaid cleanly without visual clutter. The dual-axis configuration lets Sales and Profit be compared on the same time axis without one overwhelming the other.

**Field Mapping:**  
- X-axis: Order Date (Month–Year, continuous)
- Y-axis (left): SUM(Sales)
- Y-axis (right): SUM(Profit)
- Color: Year (2024 = blue, 2025 = orange) for easy YoY comparison

**Design Principle Applied:**  
Gestalt principle of continuity — connected lines guide the eye through time naturally. Reference lines at the annual average help readers immediately identify above/below-average months.

**Mistake Avoided:**  
Did not use a bar chart for both Sales and Profit side by side — this would have created 24 groups of 2 bars, making the trend almost impossible to read. Did not start Y-axis at a non-zero value, which would exaggerate the month-to-month fluctuations.

---

## Chart 2 – Regional Performance View: Filled Map + Bar Chart

**Business Question Answered:**  
Which regions and states generate the most sales and profit? Are there geographic pockets of strength or weakness?

**Chart Type:** Filled map (choropleth) for state-level view + horizontal bar chart for regional aggregates

**Why This Chart Type:**  
Geographic data has a natural spatial dimension that a map communicates instantly — audiences immediately understand "darker = more" without needing to read a legend. The choropleth map gives a spatial overview, while the bar chart next to it gives precise regional comparisons with exact numbers. Maps alone can mislead (large but low-value states dominate visually), so the accompanying bar chart corrects for geographic size distortion.

**Field Mapping:**  
- Map: State (geographic role), color saturation = SUM(Sales)
- Bar chart: Region (rows), SUM(Sales) and SUM(Profit) (dual bars)
- Tooltip: State name, Sales, Profit, Profit Margin

**Design Principle Applied:**  
Sequential color scale (light to dark) for the choropleth — a single hue progression is intuitive and accessible. The bar chart uses consistent brand colors aligned with the region filter legend.

**Mistake Avoided:**  
Did not use a pie chart for regional share — pie charts make it very hard to compare four near-equal slices (South 30%, North 25%, East 22%, West 23%). Did not use 3D maps, which distort geographic perception.

---

## Chart 3 – Category Profitability View: Side-by-Side Bar Chart + Sub-category Bar

**Business Question Answered:**  
Which product categories and sub-categories are most and least profitable? Where is margin being eroded?

**Chart Type:** Grouped horizontal bar chart (Category level) + separate sorted horizontal bar chart (Sub-category level with profit margin %)

**Why This Chart Type:**  
Bar charts are the most reliable chart type for comparing discrete categories. Horizontal bars are preferred here because sub-category names (Furnishings, Accessories, Bookcases) are long — horizontal layout avoids angled or truncated labels. Sorting bars from highest to lowest profit immediately reveals the performance hierarchy without the reader needing to scan.

**Field Mapping:**  
- Rows: Category / Sub-category (sorted by Profit descending)
- Columns: SUM(Profit) and Profit Margin %
- Color: Red for negative profit values (loss-making); green/blue for positive
- Size/label: Exact profit figure shown at end of each bar

**Design Principle Applied:**  
Preattentive attribute — color red is used exclusively for loss-making bars. This draws the eye immediately to problem areas without requiring the reader to interpret the scale. The data-ink ratio is maximised by removing gridlines and using only left-aligned axis.

**Mistake Avoided:**  
Did not use a treemap as the primary chart — treemaps are excellent for proportional area comparisons but make it very difficult to read exact profit margin values or spot small negative figures. Did not use pie charts — the 13 sub-categories would produce an unreadable pie with 13 slices.

---

## Chart 4 – Customer Segment View: Grouped Bar Chart

**Business Question Answered:**  
How do Consumer, Corporate, and Home Office segments compare on Sales, Profit, and Return Rate? Which segment deserves the most attention?

**Chart Type:** Grouped bar chart with three metrics per segment, plus a small overlay dot chart for Return Rate

**Why This Chart Type:**  
When comparing three segments across multiple metrics, grouped bars allow direct visual comparison within each metric group. The Return Rate is shown as a dot/circle overlay on a secondary axis because its scale (0–6%) is incompatible with Sales (Cr) and Profit (Lakh) — a dot prevents the return rate from appearing visually insignificant on a large Sales axis.

**Field Mapping:**  
- Columns: Customer Segment (3 values)
- Rows: SUM(Sales), SUM(Profit) (primary axis); Return Rate % (secondary axis)
- Color: Segment color (consistent with dashboard filter)

**Design Principle Applied:**  
Consistent segment color coding across the entire dashboard — wherever a segment appears (this chart, return analysis, discount view), the same color is used. This reduces cognitive load for the reader switching between charts.

**Mistake Avoided:**  
Did not use a stacked bar for all three metrics — stacking incompatible metrics (sales in Cr, return rate in %) creates a meaningless combined bar. Did not use a radar/spider chart — although sometimes used for multi-metric segment comparison, radar charts are less intuitive and harder to read for non-analytical audiences.

---

## Chart 5 – Shipping Performance View: Bar Chart with Color Bands

**Business Question Answered:**  
How does shipping mode affect delivery speed? Which ship modes are associated with delays, and how does delivery performance relate to profit?

**Chart Type:** Horizontal bar chart (Average Delivery Days by Ship Mode) + stacked bar showing Shipping Delay Bucket distribution per mode

**Why This Chart Type:**  
Average delivery days as a bar chart gives an immediate, quantitative comparison across four ship modes. The stacked bar showing delay bucket distribution (Same Day / Fast / Standard / Slow / Very Slow) reveals the full distribution — not just the average — which is critical because averages can hide a long tail of very delayed orders.

**Field Mapping:**  
- Rows: Ship Mode
- Columns (bar 1): AVG(Delivery Days)
- Columns (bar 2): COUNT of orders by Shipping Delay Bucket (stacked, 5-color scale from green to red)
- Color: Delay Bucket (green = fast, red = very slow)

**Design Principle Applied:**  
Traffic light color coding (green → yellow → red) for delay buckets matches universal human associations with speed and urgency. Reference line at 4 days (internal SLA assumption) highlights which modes breach acceptable delivery windows.

**Mistake Avoided:**  
Did not use a scatter plot for ship mode vs delivery days — with only 4 ship modes, a scatter plot would be sparse and confusing. Did not use a pie chart for delay bucket distribution — the sequential color order matters here and is lost in a pie.

---

## Chart 6 – Discount vs Profit View: Scatter Plot

**Business Question Answered:**  
Is there a relationship between the discount level given and the profit generated? At what discount level does profitability collapse?

**Chart Type:** Scatter plot (Discount % on X-axis, Profit on Y-axis) with color-coded Discount Band and trend line

**Why This Chart Type:**  
A scatter plot is the most appropriate chart for showing the relationship between two continuous numerical variables. The negative correlation between Discount and Profit is immediately visible as a downward-sloping cluster. A trend line (linear regression) makes the relationship quantifiable. No other chart type can show this relationship as clearly — a bar chart with discount bands and average profit would lose the individual order granularity that reveals outliers.

**Field Mapping:**  
- X-axis: Discount (continuous, 0 to 0.35)
- Y-axis: Profit (continuous, negative to positive)
- Color: Discount Band (5 colors, sequential — green at 0%, red at 30%+)
- Reference line: Y = 0 (profit/loss threshold)
- Trend line: Linear regression

**Design Principle Applied:**  
The zero reference line on the Y-axis is drawn in a bold contrasting color — it is the most important threshold in the chart. Points below this line are loss-making orders. Transparency is applied to overlapping points to reveal density.

**Mistake Avoided:**  
Did not use a line chart — this would imply a temporal sequence that does not exist. Did not aggregate to average profit by discount band only — this would hide the variance and the loss-making outliers that are essential context for leadership.

---

## Chart 7 – Return Analysis View: Highlight Table (Heat Map)

**Business Question Answered:**  
Which combinations of category and customer segment have the highest return rates? Where should return reduction efforts be focused?

**Chart Type:** Highlight table (crosstab heat map) with Category (rows) × Customer Segment (columns), colored by Return Rate %

**Why This Chart Type:**  
A highlight table is the most space-efficient way to show a matrix of values where the goal is pattern recognition — in this case, identifying which Category × Segment intersections have problematic return rates. The color encoding (white = low return rate, dark red = high return rate) lets the eye immediately find the hotspots without reading individual numbers.

**Field Mapping:**  
- Rows: Category (3 values)
- Columns: Customer Segment (3 values)
- Color: Return Rate % (white-to-red diverging scale)
- Label: Return Rate % displayed in each cell

**Design Principle Applied:**  
Sequential single-hue color scale (white → light red → dark red) is used rather than a diverging scale, because all values here are positive percentages and there is no meaningful "neutral" midpoint. The darkest cells represent the highest-risk segments and immediately draw the eye.

**Mistake Avoided:**  
Did not use a stacked bar chart — with 3 categories and 3 segments, a 9-bar stacked chart would be cluttered and require excessive legend interpretation. Did not use separate pie charts per category — "small multiples" of pie charts are one of the most commonly misused chart patterns in business dashboards, making comparison nearly impossible.

---

## General Dashboard Design Principles Applied

| Principle | How Applied |
|---|---|
| **Consistency** | Same color per Region, Category, and Segment across all charts |
| **Hierarchy** | KPI cards at top (summary) → trend view → breakdown charts below |
| **Minimal clutter** | Gridlines removed; only essential axis lines kept |
| **Readable titles** | Every chart has a plain-language question as its title (e.g., "Which categories are most profitable?") |
| **Appropriate sorting** | All bar charts sorted by the primary metric (not alphabetically) |
| **No misleading scales** | All Y-axes start at zero; no truncated axes |
| **Color for meaning** | Red = loss/return risk; Green = profit/growth. No decorative colors. |
| **Business-friendly formatting** | Sales in ₹ Cr; Profit in ₹ Lakh; percentages to 1 decimal place |
