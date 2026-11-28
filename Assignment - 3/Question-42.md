# Question 42 – RIGHT JOIN

## Question

Show every department with its employees, including departments that have nobody assigned. Use a RIGHT JOIN between `employees` and `departments`, matching on `department_id`.

## Answer

```sql
SELECT e.employee_name, d.department_name
FROM employees AS e
RIGHT JOIN departments AS d
    ON e.department_id = d.department_id;
```

Departments without employees appear with `NULL` for `employee_name`.
