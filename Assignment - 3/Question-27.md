# Question 27 – Update Employee Department

## Question

The company has moved everyone in the Support department to Customer Success. Update all affected employee records.

## Answer

```sql
UPDATE employees
SET department = 'Customer Success'
WHERE department = 'Support';
```
