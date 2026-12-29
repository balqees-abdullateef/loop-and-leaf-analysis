# Loop & Leaf Sales Performance Report (January – December 2026)

![Header Image](loop_and_leaf_header_image.jpg)

## Executive Summary
Loop & Leaf processed 804 orders in 2026, generating $21,950.90 in total revenue. Subscription customers are the backbone of the business, bringing in 73.5% ($16,140.98) of all sales compared to 26.5% ($5,809.93) from one-time buyers.
Three key drivers stand out. Subscribers generate nearly triple the revenue of one-time buyers, confirming strong product loyalty. Regionally, the South leads with 270 orders (33.6%), while the Midwest (153 orders) and West (178 orders) stand out as key regions to boost brand awareness and sales. Across sales channels, the Website leads at 53% of orders, though Marketplaces still account for a heavy 40% share. To maximize growth and profit margins, Loop & Leaf should focus on keeping subscribers engaged, running targeted promotions to lift sales in the Midwest and West, and converting marketplace shoppers into direct website subscribers.

## Business Context
Loop & Leaf is a direct-to-consumer subscription tea company seeking clear visibility into customer retention, regional demand, and sales channel dependency from its 2026 order logs. Raw exports lacked explicit customer segmentation and contained real-world data quality issues, requiring a structured data cleaning pipeline and an executive dashboard to surface actionable performance metrics.

## Objectives
- Determine whether subscription customers are measurably more valuable than one-time buyers.
- Identify regional sales gaps and opportunities to balance geographic growth.
- Evaluate whether Loop & Leaf is overly dependent on a single sales channel.

## Data Overview
The dataset is Loop & Leaf's order-level sales log covering 1 January to 31 December 2026. Each row represents one order line across 804 cleaned orders, recording order dates, customer IDs, pricing, discounts, and calculated revenue across 6 product categories (Herbal Tea, Chai, Matcha, Black Tea, Green Tea, and Accessories), 4 geographic regions (South, Northeast, West, and Midwest), 3 sales channels (Website, Marketplace, and Retail Partner), and 2 customer segments (Subscribers vs. One-Time Buyers)

## Key Findings
- Loop & Leaf generated $21,950.90 in total revenue across 804 orders in 2026.
- Subscribers generated $16,140.98 (73.5% of total revenue), outperforming one-time buyers (26.5%) by nearly 2.8x.
- The South leads all regions with 270 orders (33.6% of volume), followed by the Northeast with 203 orders (25.2%).
- The Midwest (153 orders) and West (178 orders) fall well behind the South and stand out as top targets for new customer growth.
- Direct Website sales lead at 53% of orders, followed closely by Marketplace at 40%, while Retail Partners account for 8%.

![Dashboard](loop_and_leaf_dashboard.png)

## Data Cleaning and Transformation
All data cleaning and calculations were completed in Microsoft Excel.
- Removed duplicate rows and standardized spelling and capitalization in the Region and Channel columns.
- Trimmed extra spaces in the Category column.
- Replaced blank Discount Percent cells with 0%.
- Created a Subscriber column based on order frequency per CustomerID to separate subscribers from one-time buyers.
- Calculated order revenue using Quantity × UnitPrice × (1 - DiscountPercent).

## Detailed Findings & Analysis
### Customer Value (Subscribers vs. One-Time Buyers)
Loop & Leaf's subscription business is performing well. Out of $21,950.90 in total sales, subscribers brought in $16,140.98 (73.5%), while one-time buyers accounted for $5,809.93 (26.5%). Earning nearly three-quarters of total revenue from subscribers gives the business dependable cash flow and proves customers love the tea.

### Regional Demand
- **South:** 270 orders (33.6% of volume), top-performing market with strong customer demand.
- **Northeast:** 203 orders (25.2% of volume), strong second-largest market.
- **West:** 178 orders (22.1% of volume), moderate demand with room to grow.
- **Midwest:** 153 orders (19.0% of volume), lowest regional sales and largest opportunity to win new customers.

While the South and Northeast generate 58.8% of all orders, relying too heavily on two regions leaves the business vulnerable. Targeted marketing in the Midwest and West can help attract new buyers and balance sales across the country.

### Channel Concentration
- **Website:** 53% of orders, giving Loop & Leaf direct relationships with customers and higher profit margins.
- **Marketplace:** 40% of orders, great for helping new shoppers discover the brand, though relying too heavily on it exposes the business to platform fees and algorithm changes.
- **Retail Partner:** 8% of orders, a growing wholesale channel with strong potential to expand.

## Recommendations
- Keep subscribers engaged and convert one-time buyers: Offer loyalty perks and welcoming follow-up emails after a customer's first purchase to encourage one-time buyers to subscribe, since subscribers bring in 73.5% of total revenue.
-  Run targeted promotions in the Midwest and West: Launch local social media ads, starter sampler packs, and free-shipping offers in the Midwest (153 orders) and West (178 orders) to grow brand awareness and catch up with top regions.
- Protect strong sales in top regions: Keep popular teas well-stocked and offer loyalty rewards in the South and Northeast where customer demand is already strong.
- Move Marketplace shoppers to the Website: Place QR code cards or first-subscription discount codes inside Marketplace packages to encourage repeat buyers to order directly through the Loop & Leaf website and save on seller fees.

## Tools Used
- **Microsoft Excel:** Data cleaning, deduplication, and feature engineering
- **Pivot Tables:** Customer segmentation and regional/channel aggregation
- **Data Visualization:** KPI cards, charts, and interactive region slicers

## Conclusion
Loop & Leaf generated $21,950.90 in 2026 sales, with subscribers accounting for 73.5% of total revenue. Growing brand awareness in the Midwest and West through targeted promotions, maintaining strong customer loyalty in the South and Northeast, and converting repeat Marketplace buyers into direct Website subscribers give Loop & Leaf a clear path to higher revenue and stronger profit margins.

