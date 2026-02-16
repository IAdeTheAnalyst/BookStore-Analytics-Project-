# Bookstore Analytics — MySQL Data Analysis

In this project, I analyzed bookstore transactional data using MySQL 8 (Workbench) to evaluate sales performance, pricing strategy, author contribution, and customer purchasing behavior. My objective was to measure revenue trends, identify high-performing products and customers, and generate insights to support merchandising and marketing decisions.

By integrating and analyzing relational data across books, customers, and orders tables, I was able to uncover patterns in revenue generation, genre positioning, premium pricing, and customer lifetime value.

---

## Project Objectives
In this analysis, I aimed to answer the following business questions:
1. Which **titles** are the **best-sellers** by units and by revenue?
2. Which **authors** drive the most total units, and which underperform?
3. What are the **top 5 most expensive** books?
4. What is the **average price by genre** (premium vs. value)?
5. Who are our **high-value customers** (total spend **>$200**)?
6. Which **customers have not purchased yet** (targeted outreach)?
7. How much **total revenue** has been generated overall and by month?
8. Which **customers bought >3 books** (bulk buyers)?

---

## Tools & Technical Approach
In this project, I used:
- MySQL 8+ within MySQL Workbench
- Common Table Expressions (CTEs) to structure layered analysis
- Aggregate functions (SUM, COUNT, AVG, ROUND) to calculate revenue, units sold, and pricing metrics
- Window functions (SUM() OVER ()) to compute cumulative and proportional insights
- CASE expressions to categorize premium vs. value genres
- Date/time functions (STR_TO_DATE(), MONTH(), YEAR()) to analyze monthly revenue trends
- Data cleaning techniques (RENAME COLUMN, REPLACE, COALESCE, NULLIF) to ensure data integrity
- Custom ordering using FIELD() for business-friendly output formatting
I also performed relational joins across multiple tables to evaluate performance from both product and customer perspectives.
---

## Key Insights / Results
Through this analysis, I discovered:
- A small subset of titles accounted for a disproportionate share of total revenue, indicating a classic revenue concentration effect.
- Certain authors consistently outperformed others in both unit volume and revenue generation.
- Premium genres showed higher average price points, but not always the highest unit volume.
- A defined group of high-value customers generated a significant share of total revenue.
- Monthly revenue trends revealed seasonal or cyclical patterns that could inform promotional timing.
This analysis demonstrates how transactional sales data can be leveraged to optimize inventory strategy, customer targeting, pricing decisions, and promotional planning.
---

## What I Learned
Through this project, I strengthened my ability to:
- Perform multi-table relational joins for comprehensive business analysis
- Segment customers based on spending behavior
- Calculate revenue concentration and performance metrics
- Use time-based functions to analyze sales trends
- Translate raw transactional data into merchandising and marketing insights
I also gained experience analyzing customer lifetime value patterns and identifying actionable business segments such as bulk buyers and inactive customers.
--- 

## Challenges I Encountered
One challenge I faced was ensuring accurate revenue aggregation when combining quantity and total_amount fields across orders. I validated calculations carefully to avoid double counting and inconsistencies.

Another challenge involved identifying customers who had not yet purchased, which required careful use of LEFT JOIN logic to avoid excluding null records.

Additionally, categorizing genres into premium vs. value segments required thoughtful CASE logic to maintain consistent classification across the dataset.
--- 

## Dataset Overview

This project utilized three relational tables:
- books — book_id, title, author, genre, price
- customers — customer_id, name, email
- orders — order_id, customer_id, book_id, quantity, total_amount, order_date
