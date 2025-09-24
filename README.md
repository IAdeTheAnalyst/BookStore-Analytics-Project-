# 📚 Bookstore Analytics — MySQL Data Analysis

This project analyzes bookstore operations using transactional **books / customers / orders** data. By evaluating pricing, sales mix, author performance, and customer value in **MySQL 8 (Workbench)**, it measures revenue, units sold, premium genres, and monthly order activity to inform merchandising & marketing decisions.

---

## 🧠 Key Business Questions
1. Which **titles** are the **best-sellers** by units and by revenue?
2. Which **authors** drive the most total units, and which underperform?
3. What are the **top 5 most expensive** books?
4. What is the **average price by genre** (premium vs. value)?
5. Who are our **high-value customers** (total spend **>$200**)?
6. Which **customers have not purchased yet** (targeted outreach)?
7. How much **total revenue** has been generated overall and by month?
8. Which **customers bought >3 books** (bulk buyers)?

---

## 📊 Tools Used
- **SQL (MySQL 8+)** with **MySQL Workbench**
- **CTEs**, **Aggregations** (`SUM`, `COUNT`, `AVG`, `ROUND`)
- **Window Functions** (`SUM() OVER ()`)
- **CASE** bucketing, **DATE/TIME** functions (`STR_TO_DATE()`, `MONTH()`, `YEAR()`)
- **Data Cleaning** (`RENAME COLUMN`, `REPLACE`, `COALESCE`, `NULLIF`)
- Custom ordering with `FIELD()` for readable outputs

---

## 📂 Dataset Overview
**Tables:**
- `books` — `book_id`, `title`, `author`, `genre`, `price`  
- `customers` — `customer_id`, `name`, `email`  
- `orders` — `order_id`, `customer_id`, `book_id`, `quantity`, `total_amount`, `order_date`
