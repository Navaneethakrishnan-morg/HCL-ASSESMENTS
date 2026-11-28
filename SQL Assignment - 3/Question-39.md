# Question 39 – GROUP BY, COUNT and HAVING

## Question

Find departments with more than two employees. Show the department and its employee count.

## Answer

```sql
SELECT department, COUNT(*) AS employee_count
FROM employees
GROUP BY department
HAVING COUNT(*) > 2;
```
