# Module-End-2---E--Commerce-Customer-Churn-Analysis 
https://drive.google.com/drive/u/0/folders/1syh_FVFDaznE_eWLJX_oGYoPTtjcNLQX
# E-Commerce Customer Churn Analysis Using MySQL

## 📌 Project Overview

This project focuses on cleaning, transforming, and analyzing an E-Commerce Customer Churn dataset using MySQL.

The objective is to improve data quality, handle missing values and inconsistencies, perform data transformations, and analyze customer behavior to gain insights into customer churn.

## 🛠️ Tools & Technologies

- MySQL
- MySQL Workbench
- SQL

## 📂 Database Information

- **Database Name:** ecomm
- **Main Table:** customer_churn
- **Additional Table:** customer_returns

## 🎯 Project Objectives

- Handle missing values using mean and mode imputation.
- Identify and remove outliers.
- Standardize inconsistent categorical values.
- Rename, create, and drop columns.
- Analyze customer churn and purchasing behavior.
- Explore customer satisfaction, payment preferences, and cashback amounts.
- Use SQL joins to analyze customer return details.

---

## 1. Data Cleaning

### Handling Missing Values

Missing values were handled using two techniques:

**Mean Imputation:**
- WarehouseToHome
- HourSpendOnApp
- OrderAmountHikeFromlastYear
- DaySinceLastOrder

The average values were calculated using `AVG()` and rounded using `ROUND()`.

**Mode Imputation:**
- Tenure
- CouponUsed
- OrderCount

Missing values were replaced with the most frequently occurring values using `GROUP BY`, `COUNT()`, and `ORDER BY`.

### Handling Outliers

Removed records where the distance between the warehouse and the customer's home exceeded 100 km.

## 2. Handling Data Inconsistencies

Standardized inconsistent values to maintain uniformity.

### Preferred Login Device

### Preferred Order Category

### Preferred Payment Mode

## 3. Data Transformation

### Column Renaming

Renamed columns to improve readability and consistency.

### Creating New Columns

Created two new columns:

- **ComplaintReceived:** Indicates whether a customer complained.
- **ChurnStatus:** Indicates whether a customer churned or remained active.

### Dropping Unnecessary Columns

## 4. Data Exploration and Analysis

SQL queries were performed to explore customer behavior and identify patterns related to churn.

### Customer Churn Analysis

- Counted churned and active customers.
- Calculated average tenure and total cashback amount of churned customers.
- Determined the percentage of churned customers who complained.
- Identified the city tier with the highest number of churned customers preferring Laptop & Accessory products.

### Customer Preferences

- Identified the most preferred payment mode among active customers.
- Analyzed customers who prefer mobile phones for ordering.
- Calculated the average number of registered devices among UPI users.
- Identified the city tier with the highest customer count.
- Determined which gender utilized the highest number of coupons.

### Order and Cashback Analysis

- Calculated customer counts and maximum app usage hours by preferred order category.
- Analyzed total order counts among credit card users with the highest satisfaction score.
- Calculated the average satisfaction score of customers who complained.
- Identified preferred order categories among customers who used more than five coupons.
- Listed the top three order categories with the highest average cashback.
- Analyzed payment modes based on average tenure and total orders.

### Distance-Based Churn Analysis

Customers were categorized based on their distance from the warehouse:

- Very Close Distance: <= 5 km
- Close Distance: > 5 km and <= 10 km
- Moderate Distance: > 10 km and <= 15 km
- Far Distance: > 15 km

The churn status breakdown was analyzed for each distance category.

### Customer Order Analysis

Identified married custome*s living in City Tier-1 whose orde* counts exceeded the overall average.

## 5. Customer*Returns Analysis

Created an addit*onal table named `customer_returns* to analyze product returns.

### Inserting Records

Inserted eight customer return records containing:

- Return ID
- Customer ID
- Return Date
- Refund Amount

### Joining Customer and Return Details

Used an `INNER JOIN` to retrieve return details of customers who churned and made complaints.

## 6. SQL Concepts Used

The following SQL concepts were applied throughout the assignment:

- Data Cleaning
- Data Transformation
- UPDATE
- DELETE
- ALTER TABLE
- CREATE TABLE
- INSERT INTO
- CASE Statements
- Aggregate Functions
- GROUP BY
- HAVING
- ORDER BY
- LIMIT
- Subqueries
- INNER JOIN
- Primary Keys
- Foreign Keys

---

## 7. Learning Outcomes

Through this assignment, I gained practical experience in:

- Cleaning and preparing datasets using MySQL.
- Handling missing values and outliers.
- Standardizing inconsistent data.
- Transforming database structures.
- Applying aggregate functions to analyze customer behavior.
- Using subqueries for complex filtering.
- Categorizing customers using CASE statements.
- Combining multiple tables using SQL joins.
- Exploring customer churn, purchasing patterns, and customer satisfaction.

---

## ✅ Conclusion

This assignment helped me strengthen my SQL skills through practical data cleaning, transformation, and analysis.

By working with the E-Commerce Customer Churn dataset, I gained a better understanding of how SQL can be used to prepare datasets, analyze customer behavior, and explore factors associated with customer churn.

The project also improved my understanding of aggregate functions, conditional statements, subqueries, and joins in MySQL.

---


**Project:** E-Commerce Customer Churn Analysis

**Tool:** MySQL
