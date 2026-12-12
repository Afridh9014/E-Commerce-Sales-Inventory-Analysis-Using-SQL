# 🛒 E-Commerce Sales & Inventory Analysis Using SQL

<p align="center">
  <img src="https://img.shields.io/badge/SQL-MySQL-blue?style=for-the-badge&logo=mysql&logoColor=white" />
  <img src="https://img.shields.io/badge/Project-Data%20Analysis-orange?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Dataset-3000%2B%20Products-success?style=for-the-badge" />
</p>

<p align="center">
  <b>Turning E-Commerce Data into Meaningful Business Insights Using SQL</b>
</p>

---

## 📌 Table of Contents

- [Project Overview](#-project-overview)
- [Business Objectives](#-business-objectives)
- [Dataset Description](#-dataset-description)
- [Tools and Technologies](#-tools-and-technologies)
- [SQL Skills Demonstrated](#-sql-skills-demonstrated)
- [Business Questions Solved](#-business-questions-solved)
- [Key Business Insights](#-key-business-insights)
- [Project Structure](#-project-structure)
- [How to Explore This Project](#-how-to-explore-this-project)
- [Learning Outcomes](#-learning-outcomes)
- [Author](#-author)

---

## 📖 Project Overview

This project focuses on analyzing an **E-Commerce Sales and Inventory dataset containing 3,000+ product records** using MySQL.

The objective is to explore product and category-level information to understand sales performance, revenue generation, product pricing, and inventory availability.

By writing SQL queries, I addressed real-world business questions such as identifying top-selling products, analyzing category-wise revenue, monitoring stock availability, and evaluating product pricing patterns.

The analysis translates raw product data into meaningful insights that can support business decision-making.

## 🎯 Business Objectives

- Analyze revenue generated across different product categories.
- Identify the top-selling products based on units sold.
- Detect out-of-stock products with above-average sales volume.
- Identify categories with a high percentage of out-of-stock products.
- Compare discounted selling prices with Maximum Retail Price (MRP).
- Examine highly discounted products with relatively high available stock.
- Identify top-priced products within each category.

## 📊 Dataset Description

The dataset contains more than **3,000 product records** with information about product categories, pricing, discounts, sales quantity, and stock availability.

| Column | Description |
|---|---|
| `category` | Product category |
| `name` | Product name |
| `mrp` | Maximum Retail Price |
| `discountPercent` | Discount applied to the product |
| `discountedSellingPrice` | Selling price after discount |
| `quantity` | Number of units sold |
| `availableQuantity` | Current stock available |
| `outOfStock` | Indicates whether a product is out of stock |
| `weightInGms` | Product weight in grams |

**Important:** `quantity` represents units sold, whereas `availableQuantity` represents current stock. Both fields serve different purposes in the analysis.

## 🛠️ Tools and Technologies

<p>
  <a href="https://www.mysql.com/" target="_blank">
    <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" />
  </a>
  <a href="https://www.w3schools.com/sql/" target="_blank">
    <img src="https://img.shields.io/badge/SQL-025E8C?style=flat-square&logo=databricks&logoColor=white" />
  </a>
  <a href="https://dev.mysql.com/doc/" target="_blank">
    <img src="https://img.shields.io/badge/MySQL_Documentation-4479A1?style=flat-square&logo=mysql&logoColor=white" />
  </a>
</p>

- **Database:** MySQL
- **Query Language:** SQL
- **Analysis Environment:** MySQL Workbench

## 💻 SQL Skills Demonstrated

This project demonstrates practical SQL skills through business-oriented queries.

| SQL Concept | Application |
|---|---|
| Aggregate Functions | SUM(), AVG(), COUNT() |
| GROUP BY | Category-wise analysis |
| ORDER BY | Sorting products and categories |
| WHERE | Filtering products based on conditions |
| HAVING | Filtering aggregated category results |
| CASE Statements | Conditional stock and category analysis |
| Subqueries | Comparing product quantities with average values |
| Window Functions | Category-wise product ranking |
| ROW_NUMBER() | Identifying top products within categories |
| NULLIF() | Handling division-by-zero situations |

## 🔍 Business Questions Solved

The project addresses the following 10 business questions:

| # | Business Question | SQL Technique |
|---|---|---|
| 01 | Which product categories generate the highest revenue? | SUM(), GROUP BY |
| 02 | How do average discounted selling prices compare with MRP across categories? | AVG(), GROUP BY |
| 03 | What are the top 10 best-selling products based on total quantity sold? | SUM(), ORDER BY |
| 04 | Which out-of-stock products have above-average units sold? | Subquery, AVG() |
| 05 | Which categories have more than 20% of products out of stock? | CASE, COUNT(), HAVING |
| 06 | What is the in-stock versus out-of-stock ratio for each category? | CASE, SUM(), GROUP BY |
| 07 | What are the average selling price, average MRP, and their ratio by category? | AVG(), GROUP BY |
| 08 | Which product has the highest sales quantity in each category? | ROW_NUMBER(), PARTITION BY |
| 09 | Which products have discounts greater than 30% and above-average available stock? | Subquery, AVG(), WHERE |
| 10 | What are the top 5 products by discounted selling price in each category? | ROW_NUMBER(), PARTITION BY |

## 📈 Key Business Insights

Based on the observations documented in the project report:

- **Revenue Performance:** Snacks and Beverages are among the highest-revenue-generating categories.
- **Inventory Management:** Some categories have more than 20% of products out of stock, indicating potential inventory management issues.
- **Discount Analysis:** Certain heavily discounted products have relatively high available stock and may require promotional review.
- **Product Demand:** Top-selling products differ across categories, highlighting category-specific product demand.
- **Pricing Strategy:** Premium-priced products within each category can be considered for potential upselling strategies.

## 📁 Project Structure

```text
E-Commerce-Sales-Inventory-Analysis-Using-SQL/
│
├── Dataset/
│
├── EDA-Report File/
│
├── Project-Report-File/
│   └── SQL_MINI_PROJECT.pdf
│
└── README.md
```

## 🚀 How to Explore This Project

1. Explore the dataset to understand the available product, pricing, sales, and inventory columns.
2. Review the project report to understand the 10 business questions.
3. Examine the SQL query screenshots and their corresponding results.
4. Review the documented observations and business insights.

📄 **[View the SQL Mini Project Report](Project-Report-File/SQL_MINI_PROJECT.pdf)**

## 🎓 Learning Outcomes

Through this project, I gained practical experience in:

- Writing SQL queries to solve business problems.
- Analyzing sales and inventory information.
- Performing category-wise revenue analysis.
- Using subqueries and aggregate functions.
- Applying window functions for product ranking.
- Translating query results into business-oriented observations.

## 👨‍💻 Author

**Afridh Khan Pathan**

Aspiring Data Analyst | SQL | Python | Excel | Power BI

<p>
  <a href="https://github.com/Afridh9014">
    <img src="https://img.shields.io/badge/GitHub-Profile-181717?style=for-the-badge&logo=github" />
  </a>
</p>

---

<p align="center">
  <b>⭐ If you find this project useful, consider giving it a star!</b>
</p>
