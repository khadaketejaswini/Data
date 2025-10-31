# 🧠 SQL Concepts & Performance Tuning

A collection of insights and examples gained from an **insightful discussion with a data engineer** — focusing on essential SQL design principles and performance optimization.

This repository is designed for data engineers, analysts, and developers looking to deepen their understanding of SQL beyond just writing queries.

---

## 📘 Topics Covered

* **Tables, Views, Stored Procedures**

  * How to structure and modularize SQL logic.

* **Triggers**

  * Automating workflows at the database level.

* **Performance Tuning**

  * Reading execution plans and reducing table scans.
  * Using clustered vs non-clustered indexes effectively.

* **Joins**

  * INNER, LEFT, RIGHT, FULL joins and optimization techniques.

* **Keys**

  * Designing Primary and Foreign Keys for relational integrity.

* **CTE vs Temporary Tables**

  * Choosing between readability and reusability.

---

## ⚙️ Quick Performance Tips

1. Use **`EXPLAIN`** (MySQL/Postgres) or **`SET SHOWPLAN`** (SQL Server) to understand query behavior.
2. Avoid **`SELECT *`** in production.
3. Create indexes on columns used in `WHERE`, `JOIN`, or `ORDER BY`.
4. Normalize data, then denormalize selectively for analytics.
5. Cache intermediate results using **CTEs** or **Temp Tables**.

---

## 🧩 Example Query

```sql
WITH RecentSales AS (
  SELECT CustomerID, SUM(SalesAmount) AS TotalSales
  FROM Sales
  WHERE SaleDate > '2024-01-01'
  GROUP BY CustomerID
)
SELECT c.CustomerName, r.TotalSales
FROM Customers c
JOIN RecentSales r ON c.CustomerID = r.CustomerID
ORDER BY r.TotalSales DESC;
```

---


`#SQL` `#DatabaseDesign` `#PerformanceTuning` `#DataEngineering` `#Learning`

