# Question 44 – INNER JOIN, GROUP BY, SUM and HAVING

## Question

Calculate total sales by department by joining `employees`, `departments`, and `sales`. Return only departments whose combined sales exceed 50,000.00, with the amount shown to two decimal places.

## Answer

```sql
SELECT d.department_name,
       CAST(SUM(s.amount) AS DECIMAL(12,2)) AS total_sales
FROM departments AS d
INNER JOIN employees AS e
    ON d.department_id = e.department_id
INNER JOIN sales AS s
    ON e.employee_id = s.employee_id
GROUP BY d.department_id, d.department_name
HAVING SUM(s.amount) > 50000.00;
```
