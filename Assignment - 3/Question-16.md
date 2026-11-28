# Question 16 – Find Active Employees

## Question

The `employees` table has `employee_id`, `employee_name`, `department`, and `status` columns. Display the ID, name, and department for employees whose status is `Active`.

## Answer

```sql
SELECT employee_id, employee_name, department
FROM employees
WHERE status = 'Active';
```
