# 🍕 Pizza Sales Analysis using SQL

## 📌 Project Overview
The Pizza Sales Analysis using SQL project focuses on analyzing pizza sales data to uncover business insights related to sales performance, revenue generation, customer ordering patterns, and product preferences.

Using MySQL, the project explores four datasets to answer key business questions and identify trends that can help improve sales strategies and support data-driven decision-making.

## 🎯 Project Objectives
- Calculate total orders and overall revenue generated.
- Identify the highest-priced pizza and most popular pizza size.
- Determine the top 5 best-selling pizza types.
- Analyze category-wise pizza sales and quantities.
- Understand order distribution across different hours of the day.
- Calculate average daily pizza orders.
- Identify top revenue-generating pizza types.
- Analyze revenue contribution and cumulative revenue trends.
- Rank the top 3 revenue-generating pizzas within each category.

## 🛠️ Tools & Technologies
- Database: MySQL
- Language: SQL
- Techniques: Joins, Aggregate Functions, GROUP BY, ORDER BY, Subqueries, Window Functions, RANK(), and Date/Time Functions.

## 📂 Dataset Description
The project uses four CSV datasets:

| Dataset | Description |
|---|---|
| `orders.csv` | Order ID, order date, and order time |
| `order_details.csv` | Order details, pizza ID, and quantity |
| `pizzas.csv` | Pizza ID, size, and price |
| `pizza_types.csv` | Pizza name, category, and ingredients |

## 📊 Key Analysis & Findings

The analysis produced the following findings:

| Business Metric | Result |
|---|---:|
| Total Orders | 21,350 |
| Total Revenue | 817,860.05 |
| Highest-Priced Pizza | The Greek Pizza (35.95) |
| Most Ordered Pizza Size | Large (L) |
| Average Daily Pizza Quantity | 138 |

### Top 5 Best-Selling Pizza Types

1. The Classic Deluxe Pizza – 2,453
2. The Barbecue Chicken Pizza – 2,432
3. The Hawaiian Pizza – 2,422
4. The Pepperoni Pizza – 2,418
5. The Thai Chicken Pizza – 2,371

### Category-wise Sales Quantity

| Category | Quantity Sold |
|---|---:|
| Classic | 14,888 |
| Supreme | 11,987 |
| Veggie | 11,649 |
| Chicken | 11,050 |

### Top 3 Revenue-Generating Pizza Types

| Pizza Type | Revenue |
|---|---:|
| The Thai Chicken Pizza | 43,434.25 |
| The Barbecue Chicken Pizza | 42,768.00 |
| The California Chicken Pizza | 41,409.50 |

### Additional Insights
- Large pizzas are the most frequently ordered size.
- The highest number of orders occurs during the 12 PM hour.
- Classic pizzas contribute the largest share of category-wise revenue (26.91%).
- Cumulative revenue analysis helps understand sales progression over time.
- Revenue-based ranking identifies the strongest-performing pizzas within each category.

## 📈 SQL Concepts Applied
- Database creation and table management.
- Data retrieval using SELECT statements.
- Data aggregation using SUM(), COUNT(), AVG(), and ROUND().
- Joining multiple tables using INNER JOIN.
- Grouping and sorting data.
- Nested queries and subqueries.
- Window functions for cumulative revenue analysis.
- Ranking using RANK() and PARTITION BY.
- Date and time-based analysis.

## 💡 Business Insights
The analysis highlights the importance of product-level and category-level sales performance. The findings can help a pizza business:
- Focus on popular pizza varieties.
- Optimize inventory based on customer preferences.
- Identify peak ordering hours for better resource allocation.
- Evaluate revenue contribution across categories.
- Develop targeted promotional strategies for different products.

## 🏁 Conclusion
This project provided practical experience in using SQL for real-world business data analysis. By analyzing pizza sales data, I developed a better understanding of database management, complex SQL queries, data aggregation, and analytical techniques. The project demonstrates how SQL can transform raw sales data into meaningful insights that support business decisions.

---

Project: Pizza Sales Analysis using SQL  
Author: Subarna Masanta  
Email: subarnamasanta26@gmail.com
Linkedin: https://www.linkedin.com/in/subarna-masanta/
