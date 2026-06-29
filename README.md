# database_programming_assignment_31395-2025_Gentille
Sales Management System

Business Problem

Many businesses struggle to monitor customer purchases, identify their best-selling products, and analyze sales trends over time. Without a proper database system, it becomes difficult to make informed decisions regarding inventory management, customer behavior, and business growth.

The Sales Management System was developed to store and analyze information about customers, products, and orders. The system helps management understand sales performance and improve decision-making.

Database Schema

Customers Table

Column Name| Data Type| Description
customer_id| NUMBER| Primary key for customers
customer_name| VARCHAR2(100)| Customer full name
city| VARCHAR2(50)| Customer city

Products Table

Column Name| Data Type| Description
product_id| NUMBER| Primary key for products
product_name| VARCHAR2(100)| Product name
price| NUMBER(10,2)| Product price

Orders Table

Column Name| Data Type| Description
order_id| NUMBER| Primary key for orders
customer_id| NUMBER| Foreign key referencing Customers
product_id| NUMBER| Foreign key referencing Products
quantity| NUMBER| Quantity ordered
order_date| DATE| Date of order

ER Diagram

CUSTOMERS
---------
customer_id (PK)
customer_name
city
      |
      | 1
      |
      | M
ORDERS
------
order_id (PK)
customer_id (FK)
product_id (FK)
quantity
order_date
      |
      | M
      |
      | 1
PRODUCTS
--------
product_id (PK)
product_name
price

CTE Implementations

1. Simple CTE

Used to calculate total quantities ordered by each customer.

2. Multiple CTEs

Used to calculate customer purchase totals and product sales totals simultaneously.

3. Recursive CTE

Used to generate a sequence of numbers for reporting or business forecasting purposes.

4. CTE with Aggregation

Used to summarize total product sales and identify the best-selling products.

5. CTE with JOIN Operations

Used to combine customer, order, and product information into a single business report.

Window Function Implementations

Ranking Functions

- ROW_NUMBER() was used to assign unique row numbers to orders.
- RANK() was used to rank customers according to quantities purchased.
- DENSE_RANK() was used to rank customers without skipping rank numbers.
- PERCENT_RANK() was used to determine the relative ranking of customers.

Aggregate Window Functions

- SUM() OVER() calculated cumulative sales quantities.
- AVG() OVER() calculated average order quantities.
- MIN() OVER() identified the minimum quantity ordered.
- MAX() OVER() identified the maximum quantity ordered.

Navigation Functions

- LAG() compared current orders with previous orders.
- LEAD() compared current orders with future orders.

Distribution Functions

- NTILE() divided customers into sales groups.
- CUME_DIST() measured cumulative distribution of order quantities.

Analysis and Findings

Descriptive Analysis

The system recorded customer purchases for laptops, phones, and headphones. Phones were the most frequently purchased products, while laptops generated higher revenue per unit sold.

Diagnostic Analysis

The higher sales of phones were mainly due to their affordability and wider customer demand compared to laptops.

Prescriptive Analysis

The company should increase inventory for products with high demand and introduce promotions or discounts for products with lower sales performance.

References

1. Oracle Database SQL Language Reference Documentation.
2. Database Programming course materials.
3. Lecture notes provided by the instructor.
4. Oracle SQL Developer documentation.

Academic Integrity Statement

I declare that this project is my original work and that all sources of information have been properly acknowledged. I understand that submitting copied work from classmates, online repositories, or other unauthorized sources constitutes academic misconduct according to university regulations.This content covers the required README sections for your assignment submission.
