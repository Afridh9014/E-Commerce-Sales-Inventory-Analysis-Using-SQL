# 🛒 E-Commerce Sales & Inventory Analysis Using SQL

![SQL](https://img.shields.io/badge/SQL-MySQL-blue?logo=mysql&logoColor=white)
![Data Analysis](https://img.shields.io/badge/Domain-Data%20Analytics-orange)
![EDA](https://img.shields.io/badge/Analysis-EDA-green)
![Status](https://img.shields.io/badge/Project-Completed-success)

## 📌 Project Overview

This repository contains two SQL-based data analysis projects focused on understanding e-commerce product pricing, discount strategies, inventory availability, and product-level trends.

The projects demonstrate how SQL can be used to clean, transform, explore, and analyze structured datasets to generate meaningful business insights.

### 🎯 Project Objectives

- Analyze product pricing across different categories.
- Understand discount patterns and pricing strategies.
- Identify products and categories with higher discounts.
- Examine stock availability and inventory distribution.
- Perform Exploratory Data Analysis (EDA) using SQL.
- Identify pricing trends, variations, and potential inventory issues.

---

## 📂 Projects Included

### 1. E-Commerce SQL Mini Project

**Objective:** Analyze e-commerce product information to understand pricing strategies, discount patterns, and inventory availability.

**Key Analysis Areas:**

- Category-wise average product price.
- Comparison of original and discounted prices.
- Identification of high-discount categories.
- Product classification based on price ranges.
- Stock and quantity availability analysis.
- Identification of potential inventory management issues.

**SQL Concepts Used:**

- SELECT and WHERE
- GROUP BY and ORDER BY
- Aggregate Functions
- CASE Statements
- ROUND()
- Subqueries

### 2. Exploratory Data Analysis (EDA) Using SQL

**Objective:** Perform structured exploratory data analysis to understand dataset characteristics, identify variations, and discover patterns.

**EDA Activities:**

1. Data Exploration – Understanding dataset structure and columns.
2. Data Cleaning – Identifying missing and inconsistent values.
3. Descriptive Statistics – Calculating averages, minimums, maximums, and counts.
4. Category Analysis – Comparing product categories.
5. Price Distribution – Examining price ranges and variations.
6. Outlier Analysis – Identifying unusually high or low product prices.

**SQL Functions Used:**

- COUNT()
- SUM()
- AVG()
- MIN()
- MAX()
- ROUND()
- STD()
- GROUP BY
- Subqueries

---

## 🗃️ Dataset Description

The dataset contains e-commerce product and inventory information.

| Column | Description |
|---|---|
| category | Product category |
| productName | Product name |
| price | Original product price |
| discountedSellingPrice | Discounted selling price |
| quantity | Available product quantity |
| stock | Stock availability |
| weight | Product weight in grams |

---

## 💻 Sample SQL Analysis

### 1. Category-wise Price and Discount Analysis

```sql
SELECT
    category,
    ROUND(AVG(price), 2) AS avg_original_price,
    ROUND(AVG(discountedSellingPrice), 2)
        AS avg_discounted_price,
    ROUND(
        (1 - AVG(discountedSellingPrice) /
        NULLIF(AVG(price), 0)) * 100, 2
    ) AS discount_percentage
FROM categories
GROUP BY category
ORDER BY discount_percentage DESC;
```

### 2. Product Category Analysis

```sql
SELECT
    category,
    COUNT(*) AS total_products,
    ROUND(AVG(price), 2) AS avg_price,
    ROUND(STD(price), 2) AS price_std_dev
FROM categories
GROUP BY category
ORDER BY avg_price DESC;
```

---

## 📊 Key Business Insights

The analysis focuses on identifying:

- Categories offering higher average discounts.
- Differences between original and discounted prices.
- Product categories with significant price variations.
- Categories with potential inventory shortages.
- Product pricing patterns across different categories.

These insights can help businesses evaluate pricing strategies, monitor inventory availability, and identify areas for further investigation.

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| MySQL | Data querying and analysis |
| SQL | Data cleaning, transformation and EDA |
| Excel | Supporting analysis and reporting |
| GitHub | Project documentation and version control |

---

## 📁 Repository Structure

```text
E-Commerce-Sales-Inventory-Analysis-Using-SQL/
│
├── Dataset/
│
├── EDA-Report File/
│
├── Project-Report-File/
│
└── README.md
```

---

## 💡 Skills Demonstrated

- SQL Querying and Data Analysis
- Exploratory Data Analysis (EDA)
- Data Cleaning and Transformation
- Aggregate Functions and Subqueries
- Product Pricing Analysis
- Inventory Analysis
- Business Insight Generation
- Analytical Problem Solving

---

## 👨‍💻 Author

**Afridh Khan Pathan**

Aspiring Data Analyst | Python | SQL | Power BI | Excel

🔗 GitHub: https://github.com/Afridh9014

---

⭐ If you find this project useful, feel free to explore the repository and share your feedback!
