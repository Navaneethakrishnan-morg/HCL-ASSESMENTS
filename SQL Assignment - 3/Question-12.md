# Question 12 – Hospital Patient Registration

## Question

Insert the following rows into the existing `patients` table (`patient_id`, `patient_name`, `age`, `gender`, `city`):

| patient_id | patient_name | age | gender | city |
|---:|---|---:|---|---|
| 201 | Arun Kumar | 35 | Male | Chennai |
| 202 | Priya Sharma | 29 | Female | Coimbatore |
| 203 | Karthik Raj | 42 | Male | Madurai |

## Answer

```sql
INSERT INTO patients (patient_id, patient_name, age, gender, city)
VALUES
    (201, 'Arun Kumar', 35, 'Male', 'Chennai'),
    (202, 'Priya Sharma', 29, 'Female', 'Coimbatore'),
    (203, 'Karthik Raj', 42, 'Male', 'Madurai');
```
