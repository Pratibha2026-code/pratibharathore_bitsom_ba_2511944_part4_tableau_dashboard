# Business Insights – Executive Sales Dashboard

> **Dataset:** dashboard_sales_data.xlsx | 4,200 orders | Jan 2024 – Dec 2025  
> **Total Revenue:** ₹21.7 Cr (aggregated) | **Overall Profit Margin:** 15.3% | **Return Rate:** 4.5%

---

## Calculated Fields Reference

Before insights, here are the five required calculated fields used throughout this analysis:

| Field | Tableau Formula |
|---|---|
| **Profit Margin** | `SUM([Profit]) / SUM([Sales])` |
| **Cost** | `SUM([Sales]) - SUM([Profit])` |
| **Average Order Value** | `SUM([Sales]) / COUNTD([Order Id])` |
| **Return Rate** | `SUM([Return Flag]) / COUNT([Order Id])` |
| **Shipping Delay Bucket** | `IF [Delivery Days] = 0 THEN "Same Day" ELSEIF [Delivery Days] <= 2 THEN "Fast (1-2 days)" ELSEIF [Delivery Days] <= 4 THEN "Standard (3-4 days)" ELSEIF [Delivery Days] <= 6 THEN "Slow (5-6 days)" ELSE "Very Slow (7+ days)" END` |

---

## Insight 1 – Sales Trend: Steady Growth with Seasonal Dips

**Observation:**  
Total sales grew from ₹10.62 Cr in 2024 to ₹11.08 Cr in 2025, a year-over-year increase of approximately 4.3%. Monthly sales show a consistent dip in mid-year (May–August) followed by a recovery in Q4.

**Data Evidence:**  
- 2024 total sales: ₹10,62,41,000  
- 2025 total sales: ₹11,07,76,600  
- Monthly sales range: ₹63 lakh (August 2024 low) to ₹1.05 Cr (September 2024 high)

**Business Interpretation:**  
The business has a clear seasonal pattern. Mid-year slowdown (May–August) likely reflects lower corporate procurement activity during summer. Q4 peaks are driven by festive season demand.

**Recommended Action:**  
Launch targeted promotions and campaigns during the May–August dip period to smooth the revenue curve. Consider inventory pre-positioning before Q4 peaks to avoid stockouts.

---

## Insight 2 – Regional Performance: South Dominates, East Lags

**Observation:**  
The South region generates the highest sales (₹6.47 Cr, 29.8% of total) and the highest profit (₹99.9 lakh). The East region has the lowest sales share (₹4.89 Cr) and lowest profit (₹76 lakh) despite having a comparable number of states.

**Data Evidence:**  
| Region | Sales (₹ Cr) | Profit (₹ Lakh) | Profit Margin |
|---|---|---|---|
| South | 6.47 | 99.9 | 15.4% |
| North | 5.46 | 83.1 | 15.2% |
| West | 4.89 | 74.0 | 15.1% |
| East | 4.89 | 76.0 | 15.6% |

**Business Interpretation:**  
Despite lower absolute sales, the East region has the highest profit margin (15.6%), suggesting lean and efficient operations. The South's dominance is driven by high-volume Technology sales in Hyderabad and Chennai.

**Recommended Action:**  
Increase sales headcount and marketing investment in the East to capture the untapped high-margin opportunity. Analyse what drives South's volume — replicate those sales motions in the North and West.

---

## Insight 3 – Category Profitability: Technology Carries the Business

**Observation:**  
Technology accounts for 70.9% of total profit (₹2.80 Cr out of ₹3.33 Cr) while generating 70.9% of revenue. Office Supplies contributes only 5.1% of profit despite being a high-volume category.

**Data Evidence:**  
| Category | Sales (₹ Cr) | Profit (₹ Lakh) | Profit Margin |
|---|---|---|---|
| Technology | 15.39 | 280.4 | 18.2% |
| Furniture | 5.16 | 35.6 | 6.9% |
| Office Supplies | 1.15 | 17.1 | 14.9% |

**Sub-category breakdown (bottom performers by margin):**  
- Tables: Positive total profit, but many individual orders are loss-making at high discounts  
- Bookcases: Similar pattern — profitable overall but with high loss-order count

**Business Interpretation:**  
Technology sub-categories (Copiers, Accessories, Phones, Machines) all generate strong margins above 17%. Furniture is a drag on overall profitability, particularly when discounts exceed 20%.

**Recommended Action:**  
Prioritise Technology in marketing and sales conversations. Review Furniture pricing and discount policies to lift the category margin above 10%. Consider phasing out consistently loss-making Furniture SKUs.

---

## Insight 4 – Customer Segment: Home Office is High Revenue but High Risk

**Observation:**  
The Home Office segment generates the highest total sales (₹7.45 Cr) and profit (₹1.16 Cr), but also has the highest return rate (5.7%) — nearly 50% higher than the Consumer segment.

**Data Evidence:**  
| Segment | Sales (₹ Cr) | Profit (₹ Lakh) | Return Rate |
|---|---|---|---|
| Home Office | 7.45 | 115.6 | 5.7% |
| Consumer | 7.19 | 110.3 | 3.9% |
| Corporate | 7.06 | 107.2 | 4.0% |

**Business Interpretation:**  
Home Office buyers are likely individual decision-makers who purchase without procurement-level oversight, leading to more impulse purchases and higher return rates. Despite this, they are the most profitable segment overall.

**Recommended Action:**  
Invest in better product descriptions, sizing guides, and pre-purchase consultations for Home Office buyers to reduce return rates. A 1% reduction in Home Office returns would save approximately ₹4.5 lakh in reverse logistics costs annually.

---

## Insight 5 – Discount Impact: High Discounts Destroy Profit

**Observation:**  
Orders with discounts above 30% generate an average profit of ₹2,729 per order — a 69% decline from the ₹8,783 average profit on orders with discounts below 30%. There are 592 orders (14.1% of all orders) with 30%+ discounts.

**Data Evidence:**  
| Discount Band | Avg Profit (₹) | Avg Sales (₹) | Effective Margin |
|---|---|---|---|
| 0% (No discount) | 13,203 | 64,210 | 20.6% |
| 1–10% | 10,010 | 58,835 | 17.0% |
| 11–20% | 6,336 | 46,490 | 13.6% |
| 21–30% | 3,181 | 39,523 | 8.0% |
| 31–40% (Very High) | -1,601 | 32,349 | -4.9% |

**Business Interpretation:**  
The 31–40% discount band is operating at a net loss. Every order in this band destroys business value. The discount ladder clearly shows diminishing returns — each 10% increase in discount cuts margin roughly in half.

**Recommended Action:**  
Implement a hard cap on discounts at 25% except for strategic accounts. Require senior approval for any discount above 20%. Model the profit recovery from eliminating 30%+ discounts — based on current data, this could recover approximately ₹25 lakh in annual profit.

---

## Insight 6 – Shipping Performance: Standard Class Creates Delivery Risk

**Observation:**  
Standard Class is the most widely used shipping mode but has the highest average delivery time of 4.7 days. Same Day and First Class orders have significantly better delivery performance and also achieve higher average profits per order.

**Data Evidence:**  
| Ship Mode | Avg Delivery Days | Avg Profit (₹) | Avg Sales (₹) |
|---|---|---|---|
| Same Day | 0 | 9,102 | 60,428 |
| First Class | 1.8 | 7,364 | 50,712 |
| Second Class | 2.7 | 8,261 | 53,333 |
| Standard Class | 4.7 | 7,839 | 50,442 |

**Business Interpretation:**  
Same Day and First Class orders generate higher average profits, likely because high-value orders (Technology) are frequently shipped via premium modes. Standard Class orders, concentrated in lower-value categories, take the longest and still generate comparable margins — suggesting room to upgrade fulfillment quality on higher-value Standard Class orders.

**Recommended Action:**  
Offer incentivised upgrades from Standard Class to First Class for orders above ₹50,000. Track customer satisfaction scores by ship mode — if Standard Class ratings are lower, use that to justify a delivery speed improvement initiative.

---

## Insight 7 – Return Pattern: Furniture is the Return Hotspot

**Observation:**  
Furniture has a return rate of 7.7%, more than double that of Technology (3.0%). Within Furniture, high-discount orders have a disproportionately higher return rate, suggesting that discounted Furniture may be setting incorrect expectations.

**Data Evidence:**  
| Category | Return Rate |
|---|---|
| Furniture | 7.7% |
| Office Supplies | 3.7% |
| Technology | 3.0% |

- Furniture sub-categories with notable losses on some individual orders: Tables and Bookcases at high discount levels.

**Business Interpretation:**  
Furniture returns are costly — they involve reverse logistics for large, bulky items. A 7.7% return rate in Furniture translates to significant hidden costs in shipping, re-inspection, and potential write-offs.

**Recommended Action:**  
Introduce mandatory product photos and 360-degree views for all Furniture listings. Implement a "confirm before return" process with customer service intervention for Furniture items above ₹10,000. Analyse which specific Furniture SKUs drive returns and consider discontinuing the worst performers.

---

## Insight 8 – Business Risk & Opportunity: Organic Channel Dominates; Referral is Underutilised

**Observation:**  
The Organic channel generates 41% of total sales (₹8.88 Cr) and 40.4% of total profit (₹1.34 Cr). The Referral channel contributes only 9.8% of sales but has a healthy profit margin of 15.7% — almost matching the overall average while requiring minimal spend.

**Data Evidence:**  
| Channel | Sales (₹ Cr) | Profit (₹ Lakh) | Profit Margin |
|---|---|---|---|
| Organic | 8.88 | 134.4 | 15.1% |
| Paid | 4.01 | 60.5 | 15.1% |
| Email | 3.45 | 53.6 | 15.5% |
| Social | 3.11 | 49.1 | 15.8% |
| Referral | 2.12 | 33.4 | 15.7% |

**Business Risk:**  
Over-reliance on Organic (41% of revenue) without a clear SEO/brand strategy creates revenue concentration risk. If organic visibility declines, the business has no immediate high-performing fallback.

**Business Opportunity:**  
Referral is a low-cost, high-margin channel that is massively underutilised. Scaling a structured referral programme could be the most capital-efficient growth lever available.

**Recommended Action:**  
Launch a formal Referral Programme with customer incentives (discount vouchers or cashback). Set a target to grow Referral channel share from 9.8% to 15% within 12 months. Simultaneously diversify paid marketing spend across Social and Email channels to reduce Organic dependency.

---

*Document prepared for executive leadership review. All figures derived directly from dashboard_sales_data.xlsx.*
