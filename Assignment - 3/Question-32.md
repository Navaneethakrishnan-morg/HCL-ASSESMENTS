# Question 32 – Update Employee Bonus

## Question

Employees with 3 through 6 years of experience, inclusive, are eligible for a bonus worth 10% of their current salary. Calculate and store that bonus.

## Answer

```sql
UPDATE employees
SET bonus = salary * 0.10
WHERE experience_years BETWEEN 3 AND 6;
```
