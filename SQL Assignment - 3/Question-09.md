# Question 9 – Department and Employee Management

## Question

Create `departments` and `employees` tables. Department names and employee emails must be unique and required. Each employee must have a name and reference an existing department. Salary cannot be negative, and employment status defaults to `Active`. Department location is optional.

## Answer

```sql
CREATE TABLE departments (
    department_id INT PRIMARY KEY,
    department_name VARCHAR(100) NOT NULL UNIQUE,
    location VARCHAR(100)
);

CREATE TABLE employees (
    employee_id INT PRIMARY KEY,
    employee_name VARCHAR(100) NOT NULL,
    email VARCHAR(150) NOT NULL UNIQUE,
    department_id INT NOT NULL,
    salary DECIMAL(10,2),
    employment_status VARCHAR(20) DEFAULT 'Active',
    FOREIGN KEY (department_id) REFERENCES departments(department_id),
    CHECK (salary >= 0)
);
```
