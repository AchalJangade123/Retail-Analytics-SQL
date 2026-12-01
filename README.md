# 🛒 Retail Analytics Case Study Using SQL

## 📌 Project Overview
- Developed a SQL-based Retail Analytics project to analyze retail business data and generate meaningful business insights.
- Worked with three datasets: Sales Transactions, Customer Profiles, and Product Inventory.
- Performed data cleaning, data transformation, exploratory data analysis, and business analysis using MySQL.
- Identified sales trends, customer purchasing behavior, product performance, and inventory patterns.
- Transformed raw datasets into actionable insights to support data-driven business decisions.

## 🎯 Business Objectives
- 📊 Analyze overall sales performance and revenue trends.
- 👥 Understand customer purchasing behavior and buying frequency.
- 🛍️ Identify top-performing and low-performing products.
- 📦 Analyze inventory levels and product demand.
- 💰 Identify high-value customers and revenue opportunities.
- 📈 Support business growth through data-driven recommendations.

## 📂 Dataset Description
- **Sales Transactions:** Contains transaction IDs, customer IDs, product IDs, transaction dates, prices, and quantities purchased.
- **Customer Profiles:** Contains customer IDs, age, gender, location, and joining dates.
- **Product Inventory:** Contains product IDs, product names, categories, prices, and inventory details.

## 🧹 Data Cleaning & Data Preprocessing
- 🔍 Identified duplicate transaction records using GROUP BY and HAVING.
- 🗑️ Removed duplicate records using DISTINCT.
- 💲 Identified and corrected incorrect product prices by joining sales and inventory tables.
- 🔧 Handled missing customer location values by replacing NULL with 'Unknown'.
- 📅 Converted transaction date values into the DATE data type.
- ✅ Improved data consistency, accuracy, and reliability for analysis.

## 📊 Business Problems & SQL Analysis

### 1. 🧹 Duplicate Record Identification
- Identified duplicate transaction IDs.
- Removed duplicate records to maintain data accuracy.

### 2. 💲 Incorrect Price Correction
- Compared transaction prices with product inventory prices.
- Identified and corrected price mismatches using JOIN and UPDATE.

### 3. 🔧 Missing Value Handling
- Identified NULL values in customer location.
- Replaced missing values with 'Unknown'.

### 4. 📅 Date Format Standardization
- Converted transaction dates into a standardized DATE format.
- Prepared transaction data for time-based analysis.

### 5. 💰 Total Sales Summary
- Calculated total units sold and total revenue for each product.
- Ranked products based on revenue contribution.

### 6. 👥 Customer Purchase Frequency
- Calculated the number of transactions for each customer.
- Identified customers with the highest purchase frequency.

### 7. 🏷️ Product Category Performance
- Analyzed category-wise sales and units sold.
- Identified revenue-generating product categories.

### 8. 🏆 Top 10 High-Revenue Products
- Identified the top 10 products based on total revenue.
- Evaluated product contribution to overall sales.

### 9. 📉 Low-Performing Products
- Identified products with the lowest sales volume.
- Evaluated products requiring additional promotional activities.

### 10. 📈 Sales Trend Analysis
- Analyzed daily transaction counts, units sold, and total revenue.
- Identified sales patterns over time.

### 11. 📊 Month-over-Month (MoM) Sales Growth
- Calculated monthly revenue.
- Used LAG() window function to compare current-month and previous-month sales.
- Calculated MoM sales growth percentage.

### 12. 💎 High-Value Customer Identification
- Identified customers with more than 10 transactions.
- Analyzed customers spending more than ₹1,000.
- Ranked customers based on total spending.

### 13. 🛍️ Occasional Customer Analysis
- Identified customers with two or fewer transactions.
- Analyzed their purchasing frequency and total spending.

### 14. 🔁 Repeat Purchase Analysis
- Identified customers purchasing the same products multiple times.
- Analyzed repeat purchasing patterns.

### 15. ❤️ Customer Loyalty Analysis
- Identified customers' first and last purchase dates.
- Calculated the number of days between first and last purchases.
- Evaluated customer purchasing consistency.

### 16. 👥 Customer Segmentation
- Segmented customers based on total purchase quantities.
- Classified customers into Low, Medium, and High purchase segments.
- Analyzed customer distribution across different segments.

## 🛠️ Tools & Technologies
- 🗄️ MySQL – Database management and querying.
- 💻 SQL – Data cleaning, transformation, and analysis.
- ⚙️ MySQL Workbench – SQL query development and execution.

## 🧠 SQL Concepts & Functions Used
- SELECT, WHERE, ORDER BY
- GROUP BY and HAVING
- DISTINCT and LIMIT
- Aggregate Functions – SUM(), COUNT(), AVG(), MIN(), MAX()
- JOINs – INNER JOIN
- CASE WHEN statements
- Subqueries
- Common Table Expressions (CTEs)
- Window Functions – LAG()
- Date Functions – DATE_FORMAT(), MONTH(), DATEDIFF()
- Data Manipulation – UPDATE, ALTER, DROP, CREATE TABLE

## 📌 Key Business Insights & Analysis Areas

### 💰 1. Sales Performance
- Evaluated total revenue, orders, and units sold.
- Analyzed monthly and yearly sales trends.
- Identified peak sales periods and revenue patterns.
- Calculated Average Order Value (AOV).

### 🏆 2. Product Performance
- Identified the top 5 best-selling products by quantity.
- Identified products generating the highest revenue.
- Compared high-performing and low-performing products.
- Evaluated category-wise revenue contribution.

### 👥 3. Customer Behavior
- Identified high-value customers based on total spending.
- Analyzed repeat purchases and customer retention patterns.
- Segmented customers based on purchasing behavior.
- Identified customers contributing the highest revenue.

### 📦 4. Inventory Analysis
- Identified products with low stock availability.
- Analyzed the relationship between product sales and inventory levels.
- Identified slow-moving products with excess inventory.
- Highlighted products requiring stock replenishment.

## 💡 Business Recommendations
- 📢 Focus marketing campaigns on high-performing products.
- 🎁 Introduce loyalty programs and personalized offers to retain valuable customers.
- 📦 Optimize inventory based on product demand and sales trends.
- 📈 Improve promotional strategies during low-performing sales periods.
- 🎯 Use customer purchasing patterns for targeted marketing campaigns.
- 💰 Focus on increasing repeat purchases and customer lifetime value.

## 📊 Key Performance Indicators (KPIs)
- 💰 Total Revenue
- 🛒 Total Orders
- 📦 Total Units Sold
- 💵 Average Order Value (AOV)
- 👥 Unique Customers
- 🔁 Repeat Customer Rate
- 🏆 Top 5 Best-Selling Products
- 🏷️ Category-wise Revenue
- ⚠️ Low-Stock Product Count

## 🏁 Project Conclusion
- Successfully performed end-to-end retail data analysis using SQL.
- Cleaned and transformed raw datasets to improve data quality.
- Analyzed sales performance, customer behavior, product trends, and inventory patterns.
- Applied SQL joins, aggregate functions, CTEs, subqueries, and window functions to solve real-world business problems.
- Generated actionable business recommendations to support better decision-making.

## 📁 Project Structure
- 📂 data/ – Contains raw datasets.
- 📂 sql/ – Contains SQL queries for data cleaning and analysis.
- 📂 insights/ – Contains key business findings and recommendations.

## 🚀 Project Outcome
- Demonstrated practical SQL skills through a real-world retail analytics case study.
- Developed analytical thinking and problem-solving skills.
- Gained experience in transforming raw business data into meaningful insights.
