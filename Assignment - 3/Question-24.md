# Question 24 – Find Employees Using Multiple Conditions

## Question

List the employee name, department, experience, and salary for employees who are in IT, Data Science, or Engineering; have 3 to 8 years of experience inclusive; and have the letter `a` in their name.

## Answer

```sql
SELECT employee_name, department, experience_years, salary
FROM employees
WHERE department IN ('IT', 'Data Science', 'Engineering')
  AND experience_years BETWEEN 3 AND 8
  AND employee_name LIKE '%a%';
```
