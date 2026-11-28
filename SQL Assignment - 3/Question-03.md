# Question 3 – Employee Management

## Question

Create an `employees` table with an employee ID, name, department, and salary. The ID must be the primary key. Use `INT`, `VARCHAR(100)`, `VARCHAR(50)`, and `DECIMAL(10,2)` for those columns.

## Answer

```sql
CREATE TABLE employees (
    employee_id INT PRIMARY KEY,
    employee_name VARCHAR(100),
    department VARCHAR(50),
    salary DECIMAL(10,2)
);
```
