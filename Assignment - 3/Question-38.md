# Question 38 – GROUP BY and COUNT

## Question

Count the employees in each department in the `employees` table.

## Answer

```sql
SELECT department, COUNT(*) AS employee_count
FROM employees
GROUP BY department;
```
