# Blinkit Sales Analysis Project Report

## 1. Project Objective

The Blinkit Sales Analysis Project aims to analyze outlet performance, item sales distribution, and customer satisfaction metrics. Using Power BI, the project visualizes key business indicators such as total sales, average rating, outlet size contribution, and item type trends. The insights help Blinkit identify high-performing outlet categories and optimize inventory and marketing strategies.

## 2. Data Cleaning and Preparation

The dataset was cleaned and standardized before performing analysis in Power BI. Key steps included:

- Removed duplicates and null values from sales, rating, and outlet-related fields.
- Standardized categorical data such as **Outlet Type**, **Item Type**, and **Outlet Size**.
- Converted numeric columns (Sales, Rating) to appropriate data types for aggregation.
- Created calculated columns for **Item Visibility** and **Fat Content Category** to support visuals.
- Added a **Year** column extracted from establishment dates to analyze outlet growth trends.

## 3. Data Modelling

The data model in Power BI was structured using a star schema. The primary fact table, **BlinkIT Grocery Data**, contains transaction-level details such as Sales, Rating, Item Type, and Outlet ID. Supporting dimension tables (Outlet, Item, and Date) were linked through unique keys, enabling interactive filtering and time-based analysis.

## 4. Dashboard Overview

The Power BI dashboard provides an at-a-glance summary of sales performance across outlet types, sizes, and locations. It features KPI cards, pie charts, and bar graphs that allow users to explore trends in total sales, item distribution, and average ratings.

**Key visuals include:**

- KPI cards showing **Total Sales** ($1.2M), **Number of Items** (9K), **Average Sales** (141), and **Average Rating** (3.92).
- Sales distribution by **Outlet Establishment Year** to observe historical performance.
- Outlet Size contribution breakdown into **Small**, **Medium**, and **High** segments.
- Sales by **Fat Content** and **Item Type** for nutritional and product category analysis.
- Outlet Type performance table displaying **Total Sales**, **Items Sold**, and **Average Rating** per type.

## 5. Insights and Findings

- **Total Sales** amount to $1.2M across 9K items with an average rating of **3.92**.
- **Medium-sized outlets** contribute the highest sales ($507.9K), followed by **Small outlets** ($444.8K).
- **Tier 3 locations** account for $472K in total sales, indicating strong performance in lower-tier markets.
- **Regular fat content** products outperform low-fat products, generating $776K in sales.
- **Top-selling categories** include Fruits, Snacks, and Household items, each contributing over $0.14M in revenue.
- **Supermarket Type 1** outlets dominate with $787.5K in sales and consistent customer ratings.

## 6. Recommendations

- Expand operations in **Tier 3** locations, leveraging strong customer demand.
- Increase inventory for high-selling categories such as **Fruits** and **Snacks**.
- Encourage balanced fat content product sales by offering promotions on **low-fat options**.
- Focus marketing efforts on **Medium-sized outlets**, which generate the highest revenue share.
- Monitor outlet-level ratings to improve customer experience consistency across all store types.

## 7. Conclusion

The Blinkit Sales Analysis Dashboard offers valuable insights into outlet and product performance. By understanding sales trends, outlet contributions, and customer preferences, Blinkit can make data-driven decisions to enhance operational efficiency, customer satisfaction, and overall profitability.

