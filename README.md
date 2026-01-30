# SQL Queries

## Overview

This file contains sample SQL queries used for manual data validation and basic database testing.

The queries are created to practice:
- validating data using SELECT statements
- checking relationships between tables using JOINs
- filtering, grouping, and sorting data
- working with NULL values and missing data
- understanding basic database structure and logic

---

## Database Structure

### customers
| Column | Description |
|------|------------|
| id | Customer ID (Primary Key) |
| name | Customer name |
| email | Customer email |
| country | Customer country |
| is_active | Active status |
| created_at | Creation date |

### subscriptions
| Column | Description |
|------|------------|
| id | Subscription ID (Primary Key) |
| customer_id | Customer ID (Foreign Key) |
| plan | Subscription plan |
| price | Subscription price |
| status | Subscription status (active, paused, canceled) |
| started_at | Start date |
| ended_at | End date |

### payments
| Column | Description |
|------|------------|
| id | Payment ID (Primary Key) |
| subscription_id | Subscription ID (Foreign Key) |
| amount | Payment amount |
| paid_at | Payment date |
| status | Payment status (success, failed) |

---

## Table Relationships

customers.id → subscriptions.customer_id  
subscriptions.id → payments.subscription_id  

---

## SQL Queries

### 1. Get all active customers. SELECT + WHERE (boolean
```sql
SELECT name
FROM customers
WHERE is_active = true;
```
### 2. Get customers from Germany. SELECT + WHERE (string equality)
```sql
SELECT name, country
FROM customers
WHERE country = 'Germany';
```
### 3. Find customers without email. SELECT + WHERE (NULL handling)
```sql
SELECT name
FROM customers
WHERE email IS NULL OR email = '';
```
### 4. Get premium subscriptions with price greater than 20. SELECT + WHERE (numeric comparison)
```sql
SELECT customer_id
FROM subscriptions
WHERE plan = 'premium'
  AND price > 20;
```
### 5. Find canceled subscriptions with end date. SELECT + WHERE (business logic + NULL)
```sql
SELECT customer_id
FROM subscriptions
WHERE status = 'canceled'
  AND ended_at IS NOT NULL;
```
### 6 Get customers and their subscription plans. INNER JOIN
```sql
SELECT c.name, s.plan
FROM customers c
JOIN subscriptions s
  ON c.id = s.customer_id;
```
### 7. Find customers who never had subscriptions. LEFT JOIN + IS NULL
```sql
SELECT c.name
FROM customers c
LEFT JOIN subscriptions s
  ON c.id = s.customer_id
WHERE s.customer_id IS NULL;
```
### 8. Get subscriptions started within a date range. WHERE + BETWEEN (date range)
```sql
SELECT customer_id, started_at
FROM subscriptions
WHERE started_at BETWEEN '2024-01-01' AND '2024-12-31';
```
### 9. Count subscriptions per plan. GROUP BY + COUNT
```sql
SELECT plan, COUNT(*) AS subscriptions_count
FROM subscriptions
GROUP BY plan;
```
## 10. Find top customers by total payment amount. JOIN (multiple) + SUM + GROUP BY + HAVING + ORDER BY
```sql
SELECT 
    c.id,
    c.name,
    SUM(p.amount) AS total_paid
FROM customers c
JOIN subscriptions s
    ON c.id = s.customer_id
JOIN payments p
    ON s.id = p.subscription_id
WHERE p.status = 'success'
GROUP BY c.id, c.name
HAVING SUM(p.amount) > 100
ORDER BY total_paid DESC;
```
