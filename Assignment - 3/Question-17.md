# Question 17 – Find Employees from Selected Departments

## Question

Display the employee name, department, and salary for employees in either the IT or Finance department.

## Answer

```sql
SELECT employee_name, department, salary
FROM employees
WHERE department IN ('IT', 'Finance');
```
