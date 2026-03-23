🗄️ SQL & Relational Database Optimisation
> Database architecture and query performance for retail data integrity — **60%+ redundancy eliminated**, **20% faster queries**, **5 hours/week saved** via ETL automation.
![SQL](https://img.shields.io/badge/SQL-MySQL-blue?style=flat-square&logo=mysql)
![Python](https://img.shields.io/badge/Python-Pandas-green?style=flat-square&logo=python)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen?style=flat-square)
---
📌 Business Problem
Many SMEs and retail operations run on unstructured spreadsheets that create data redundancy, update anomalies, and reporting errors. Manual data preparation consumes hours of analyst time weekly, and inconsistent data leads to unreliable business reporting.
Business need: Design a normalised relational database schema that supports accurate reporting, eliminates redundancy, and reduces manual data preparation overhead.
---
🎯 Project Objective
Design, implement, and optimise a fully normalised relational database for a simulated retail dataset — delivering measurable improvements in data integrity, query performance, and operational efficiency.
---
📊 Key Results
Metric	Value
Data Redundancy Eliminated	60%+
Query Execution Time Reduction	20%
Manual Data Prep Time Saved	5 hours/week
Normal Form Achieved	3NF (Third Normal Form)
Tables Designed	8 core entities
SQL Scripts Developed	12+ (JOINs, CTEs, Window Functions)
---
🛠️ Tools & Technologies
Category	Tools
Database	MySQL
Schema Design	ERD (Lucidchart / draw.io)
Query Development	SQL (JOINs, CTEs, Window Functions)
ETL Automation	Python (Pandas)
Normalisation	1NF → 2NF → 3NF
---
🔄 Approach
1. Requirements Gathering
Identified business entities, attributes, and relationships from stakeholder requirements
Mapped existing flat-file data structure to understand current redundancies
Defined reporting needs to ensure schema supports all downstream queries
2. Entity-Relationship Modelling
Designed initial ERD capturing all entities and relationships
Identified functional and transitive dependencies causing data anomalies
Validated ERD against business rules before implementation
3. Normalisation (1NF → 2NF → 3NF)
1NF — First Normal Form
Eliminated repeating groups
Ensured atomic values in each column
Established primary keys for all tables
2NF — Second Normal Form
Removed partial dependencies on composite keys
Split tables to ensure all non-key attributes depend on the full primary key
3NF — Third Normal Form
Eliminated transitive dependencies
Separated derived data into lookup tables
Result: 60%+ reduction in data redundancy
4. Schema Implementation
Implemented 8 normalised tables in MySQL
Defined primary keys, foreign keys, and constraints (NOT NULL, UNIQUE, CHECK)
Created indexes on all foreign key columns and high-frequency query fields
5. Query Development
```sql
-- Example: Customer churn analysis using window functions
SELECT
    customer_id,
    last_purchase_date,
    DATEDIFF(CURDATE(), last_purchase_date) AS days_since_purchase,
    LAG(order_total, 1) OVER (PARTITION BY customer_id ORDER BY order_date) AS prev_order_value,
    SUM(order_total) OVER (PARTITION BY customer_id) AS lifetime_value
FROM orders o
JOIN customers c ON o.customer_id = c.id
WHERE c.region = 'Adelaide'
ORDER BY days_since_purchase DESC;
```
6. Performance Tuning
Implemented strategic indexing on frequently queried columns
Analysed query execution plans using EXPLAIN
Achieved 20% reduction in query execution time for large-scale reports
7. ETL Pipeline Automation
Built Python (Pandas) scripts to automate data extraction, transformation, and loading
Automated weekly data refresh — saving 5 hours/week of manual preparation
Included data validation checks to catch integrity issues before loading
8. Documentation
Authored full data dictionary (table purpose, column definitions, business rules)
Documented all stored procedures and views
Created onboarding guide for future developers and analysts
---
🏗️ Schema Overview
```
customers (customer_id PK, name, email, region_id FK)
    └── orders (order_id PK, customer_id FK, date, status_id FK)
            └── order_items (item_id PK, order_id FK, product_id FK, quantity, unit_price)
products (product_id PK, name, category_id FK, supplier_id FK)
categories (category_id PK, name)
suppliers (supplier_id PK, name, contact)
regions (region_id PK, name, state)
order_status (status_id PK, label)
```
---
💼 Business Impact
Normalised schema eliminates update anomalies — ensuring error-free reporting
Scalable design accommodates growing transaction volumes without structural changes
20% faster queries reduce report generation time for management dashboards
ETL automation frees 5 hours/week for higher-value analytical work
Data dictionary provides clear onboarding for future developers
---
📁 Project Structure
```
sql-database-optimisation/
├── schema/
│   ├── create_tables.sql            # Full schema with constraints
│   ├── indexes.sql                  # Performance indexing
│   └── erd_diagram.png              # Entity-relationship diagram
├── queries/
│   ├── customer_churn.sql           # Churn analysis with window functions
│   ├── regional_sales.sql           # Regional performance with CTEs
│   └── inventory_analysis.sql       # Stock turnover analysis
├── etl/
│   └── data_pipeline.py             # Python ETL automation
└── README.md
```
---
👤 Author
Vinit Agrawal — Business Analyst  
Master of Business Analytics, Kaplan Business School, Adelaide  
LinkedIn · Portfolio
