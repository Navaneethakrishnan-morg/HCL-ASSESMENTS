# Question 20 – Find Employees Within Salary Range and Department

## Question

Return the name, department, and salary of employees in IT or Finance whose salary falls between 50,000 and 80,000, inclusive.

## Answer

```sql
SELECT employee_name, department, salary
FROM employees
WHERE department IN ('IT', 'Finance')
  AND salary BETWEEN 50000.00 AND 80000.00;
```
