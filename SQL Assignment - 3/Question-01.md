# Question 1 – College Course Catalog

## Question

A college needs a `courses` table to store each course's ID, name, duration in months, and fee. Use the specified types: `INT`, `VARCHAR(100)`, `INT`, and `DECIMAL(10,2)`, respectively.

## Answer

```sql
CREATE TABLE courses (
    course_id INT,
    course_name VARCHAR(100),
    duration_months INT,
    course_fee DECIMAL(10,2)
);
```
