
# Customer & Sales Analytics Using SQL

##  Project Overview

This project focuses on analyzing customer and sales data using **SQL Server** to extract meaningful business insights. The analysis is performed on sales transactions, customer information, and product information using SQL queries, CTEs, aggregate functions, window functions, joins, date functions, and customer/product segmentation techniques.

The main objective of this project is to transform raw transactional data into useful analytical information that can support business decisions related to **customer behavior, sales performance, product performance, and customer segmentation**.

---

##  Project Objectives

* Analyze customer purchasing behavior.
* Calculate total sales and total orders for customers.
* Identify customer lifetime and last purchase date.
* Calculate customer recency and average order value.
* Segment customers based on spending and relationship duration.
* Segment products based on their cost.
* Analyze sales contribution by product category.
* Calculate each category's percentage contribution to overall sales.
* Practice real-world SQL techniques used in data analytics.

---

##  Data Model

The analysis uses three main tables:

### `fact_sales`

Contains transactional sales information such as:

* `order_number`
* `product_key`
* `customer_key`
* `order_date`
* `sales_amount`
* `quantity`

### `dim_customers`

Contains customer information such as:

* `customer_key`
* `customer_number`
* `first_name`
* `last_name`
* `birthdate`

### `dim_products`

Contains product information such as:

* `product_key`
* `product_name`
* `cost`
* `category`

---

##  SQL Analysis Performed

### 1. Product Cost Segmentation

Products are categorized according to their cost:

* Below 100
* Between 100–500
* Between 500–1000
* Above 1000

The number of products in each cost segment is then calculated.

### 2. Customer Segmentation

Customers are categorized according to their spending and relationship duration:

* **VIP** — customer relationship of at least 12 months and spending above the defined threshold.
* **Regular** — customer relationship of at least 12 months but lower spending.
* **New** — customers who do not meet the previous conditions.

The analysis calculates first order, last order, total spending, and customer lifespan before assigning the segment.

### 3. Category Sales Contribution

Sales are aggregated by product category and compared against overall sales.

The analysis calculates:

* Category sales
* Overall sales
* Percentage contribution of each category
* Category ranking by sales

A window function is used to calculate overall sales without requiring another separate aggregation query.

### 4. Customer-Level Sales Analysis

A customer-level analytical table is created using CTEs.

The analysis calculates:

* Total orders
* Total sales
* Total quantity
* Total products purchased
* Last order date
* Customer lifespan
* Customer age
* Age group
* Customer segment
* Recency
* Average order value
* Average monthly spending

---

##  SQL Concepts Practiced

This project helped me practice several important SQL concepts:

### Basic SQL

* `SELECT`
* `WHERE`
* `ORDER BY`
* `GROUP BY`
* `CASE`
* `DISTINCT`

### Aggregate Functions

* `SUM()`
* `COUNT()`
* `COUNT(DISTINCT)`
* `MIN()`
* `MAX()`

### SQL Joins

* `LEFT JOIN`

### CTEs

* `WITH`
* Multiple CTEs
* Breaking complex analytical problems into smaller steps

### Date Functions

* `FORMAT()`
* `DATEDIFF()`
* `GETDATE()`
* `MIN()` and `MAX()` for date analysis

### String Functions

* `CONCAT()`

### Window Functions

* `SUM() OVER()`

### Business Analysis Techniques

* Customer segmentation
* Product segmentation
* Sales contribution analysis
* Customer lifetime analysis
* Recency analysis
* Average order value
* Average monthly spending

---

##  Business Questions Answered

This project demonstrates how SQL can answer practical business questions such as:

1. How many products fall into each cost range?
2. How many customers are VIP, Regular, or New?
3. Which product categories generate the most sales?
4. What percentage of total sales does each category contribute?
5. How much has each customer spent?
6. How many orders has each customer placed?
7. How many products has each customer purchased?
8. When did each customer last place an order?
9. How long has each customer been active?
10. How recently did each customer purchase?
11. What is the average order value for each customer?
12. What is the average monthly spending for each customer?
13. How should customers be segmented based on their purchasing behavior?

---

##  Tools & Technologies

* **SQL Server**
* **SQL Server Management Studio (SSMS)**
* **Beekeeper Studio**
* **GitHub**
* SQL

---


##  Key Learning

Through this project, I practiced converting business requirements into SQL queries and learned how to structure complex analytical queries using **CTEs, aggregations, joins, CASE statements, date functions, and window functions**.

The project also helped me understand how raw transactional data can be transformed into customer-level and product-level analytical information that can be used for business decision-making.

---

## Future Improvements

Future improvements to this project can include:

* Creating a Power BI dashboard using the SQL output.
* Adding monthly and yearly sales trend analysis.
* Performing RFM customer segmentation.
* Analyzing customer retention and churn.
* Creating product performance rankings.
* Adding year-over-year sales analysis.
* Building automated SQL reporting.
* Connecting the SQL Server database directly to Power BI.

---

##  Skills Demonstrated

**SQL | Data Cleaning | Data Analysis | Customer Segmentation | Product Segmentation | Sales Analysis | CTEs | Joins | Aggregations | Window Functions | Date Analysis | Business Analytics**
