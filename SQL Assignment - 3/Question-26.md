# Question 26 – Correct Patient Contact Number

## Question

The contact number for patient `1003` was entered incorrectly. Change it to `9876543212`.

## Answer

```sql
UPDATE patients
SET contact_number = '9876543212'
WHERE patient_id = 1003;
```
