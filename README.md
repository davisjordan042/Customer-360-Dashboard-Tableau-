# Customer-360-Dashboard-Tableau
Built a Customer 360 analytics dashboard to analyze customer value, purchasing behavior, engagement, and review patterns using transactional, event, and review data.
## Data
Processed and joined using a star-schema model in Tableau.
- Users
- Orders
- Order Items
- Products
- Events
- Reviews

## Approach
- Designed a star schema with order_items as the central fact table.
- Used physical joins to correctly link orders, users, products, events, and reviews.
- Created calculated measures for:
    - Lifetime Value
    - Average Order Value
    - Repeat Purchases
    - Engagement
    - Review Score

## Screenshots
<p align='center'>
<img width="1920" height="1080" alt="Customer 360 Overview" src="https://github.com/user-attachments/assets/41a7e61e-4e5e-47cf-887e-7a9e96900d81" />
  <br>
  <em>Customer 360 Overview</em>
</p>

## Valuable Insights
- A small group of customers contributes the majority of lifetime revenue.
- Higher engagement correlates with higher repeat purchases.
- Customers with higher review ratings show stronger retention behavior.

## Tools
- Tableau Public
- SQL (for data preparation)
