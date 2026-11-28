# Question 41 – GROUP BY, AVG and HAVING

## Question

Show departments whose average employee salary is greater than 60,000.00. Return the department and its average salary to two decimal places.

## Answer

```sql
SELECT department,
       CAST(AVG(salary) AS DECIMAL(12,2)) AS average_salary
FROM employees
GROUP BY department
HAVING AVG(salary) > 60000.00;
```
