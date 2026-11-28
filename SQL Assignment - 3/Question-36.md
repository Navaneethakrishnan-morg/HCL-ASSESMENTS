# Question 36 – INNER JOIN

## Question

The `employees` table has `employee_name` and `department_id`; `departments` has `department_id` and `department_name`. Use an INNER JOIN to show each employee with their department name.

## Answer

```sql
SELECT e.employee_name, d.department_name
FROM employees AS e
INNER JOIN departments AS d
    ON e.department_id = d.department_id;
```
