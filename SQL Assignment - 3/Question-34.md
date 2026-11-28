# Question 34 – Update Employee Designation and Salary

## Question

Promote employees who are currently Software Engineers and have at least five years of experience. Set their designation to Senior Software Engineer and increase their salary by 12%.

## Answer

```sql
UPDATE employees
SET designation = 'Senior Software Engineer',
    salary = salary * 1.12
WHERE designation = 'Software Engineer'
  AND experience_years >= 5;
```
