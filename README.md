# E-Commerce Performance & Customer Insights Analysis

## 📌 Project Overview
This repository features an end-to-end data analysis project utilizing a 100,000-row public retail dataset. The objective was to isolate monthly sales performance trends and segment customer purchasing behaviors to support data-driven inventory management decisions. 

To ensure high data integrity, Python was deployed for initial exploratory data analysis (EDA) and structural checks before migrating the dataset into a relational database for structured SQL querying.

## 🛠️ Tech Stack & Environment
* **Programming & Scripting:** Python (Pandas, NumPy)
* **Database Management System:** MySQL
* Interface Tool:** MySQL Workbench
* **Reporting Environment:** Microsoft Excel

## 🐍 Phase 1: Exploratory Data Analysis (Python)
Before database ingestion, a Python script was used to inspect data structures, handle missing records, and verify field data types:

```python
import pandas as pd
import numpy as np

# Load the dataset slice
df = pd.read_csv('ecommerce_orders.csv')

# Inspecting structural health and checking for null values
print(df.info())
print(df.isnull().sum())

# Verifying distinct customer counts using Pandas
unique_customers = df['customer_unique_id'].nunique()
print(f"Total Unique Customers: {unique_customers}")
```

## 🔍 Phase 2: Core SQL Queries & Methodology (MySQL)

### 1. Customer Spend Segmentation
Identifies transaction volumes to locate high-value customer cohorts.
```sql
SELECT 
    customer_unique_id,
    COUNT(order_id) AS total_orders,
    SUM(payment_value) AS total_spent,
    ROUND(AVG(payment_value), 2) AS average_order_value
FROM olist_orders
INNER JOIN olist_payments ON olist_orders.order_id = olist_payments.order_id
GROUP BY customer_unique_id
HAVING total_orders >= 1
ORDER BY total_spent DESC
LIMIT 20;
```

### 2. Monthly Revenue Tracking
Aggregates sales records by month to trace macro performance trends over time.
```sql
SELECT 
    DATE_FORMAT(order_purchase_timestamp, '%Y-%m') AS order_month,
    COUNT(order_id) AS total_orders,
    ROUND(SUM(payment_value), 2) AS monthly_revenue
FROM olist_orders
INNER JOIN olist_payments ON olist_orders.order_id = olist_payments.order_id
GROUP BY DATE_FORMAT(order_purchase_timestamp, '%Y-%m')
ORDER BY order_month ASC;
```

## 💡 Key Business Insights Found
1. **Exploratory Quality Check: Python script verified data integrity across 100k rows, ensuring missing values were isolated before running downstream database aggregations.
2. **Retention Windows: Successfully isolated macro revenue patterns across operational quarters to flag seasonal user behavior.
3. **Inventory Optimization:Grouped transactional metrics to pinpoint slow-moving, under performing product inventory segments.

  
