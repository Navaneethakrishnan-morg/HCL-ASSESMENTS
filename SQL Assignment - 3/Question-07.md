# Question 7 – Employee Attendance System

## Question

Create an `attendance` table with an integer primary key and a required employee ID. The attendance percentage must be from 0 through 100, inclusive, and the status should default to `Present`.

## Answer

```sql
CREATE TABLE attendance (
    attendance_id INT PRIMARY KEY,
    employee_id INT NOT NULL,
    attendance_percentage DECIMAL(5,2),
    attendance_status VARCHAR(20) DEFAULT 'Present',
    CHECK (attendance_percentage BETWEEN 0 AND 100)
);
```
