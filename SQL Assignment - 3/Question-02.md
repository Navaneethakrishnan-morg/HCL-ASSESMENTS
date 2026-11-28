# Question 2 – Hospital Patient Records

## Question

Create a `patients` table for patient ID, name, age, gender, and city. Use `INT` for the ID and age, `VARCHAR(100)` for the name, `VARCHAR(20)` for gender, and `VARCHAR(50)` for city.

## Answer

```sql
CREATE TABLE patients (
    patient_id INT,
    patient_name VARCHAR(100),
    age INT,
    gender VARCHAR(20),
    city VARCHAR(50)
);
```
