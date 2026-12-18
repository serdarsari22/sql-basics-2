# SQL Basics – Part 2: JOINs and Multi-Table Queries

This repository contains my SQL practice queries for the second part of my SQL learning path.
The focus is on combining data from multiple tables with JOINs and answering
business questions with aggregate queries.

## Topics Covered

- **INNER JOIN** – returning only the rows that match in both tables
- **LEFT JOIN / RIGHT JOIN** – keeping all rows from one table, even without a match
- **FULL OUTER JOIN** – keeping all rows from both tables
- **SELF JOIN** – joining a table to itself (e.g., employees and their managers)
- **Multiple JOINs** – combining three or more tables in one query
- **GROUP BY and HAVING** – aggregating joined data (COUNT, SUM, AVG, MIN, MAX)
- **Filtering and sorting** – WHERE, ORDER BY, aliases

## Repository Structure

Each `.sql` file in this repository focuses on one topic from the list above.
The queries are commented so that each step can be followed easily.

## Example Query

```sql
-- Total order amount per customer, including customers with no orders
SELECT c.customer_name,
       COUNT(o.order_id)          AS order_count,
       COALESCE(SUM(o.amount), 0) AS total_amount
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id
GROUP BY c.customer_name
ORDER BY total_amount DESC;
```

## How to Use

1. Open any `.sql` file in your SQL editor (e.g., SSMS, pgAdmin, DBeaver or MySQL Workbench).
2. Run the queries on the sample tables to see the results.

## What I Learned

- How the choice of JOIN type changes the result set
- Handling NULL values that appear after outer joins (COALESCE)
- Writing readable queries with aliases and clear formatting

## Author

**Serdar Sari** – Mathematical Engineering graduate, Data & Business Analyst
[LinkedIn](https://linkedin.com/in/serdar-sari) · [GitHub](https://github.com/serdarsari22)
