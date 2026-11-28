# Question 19 – Find Customers by Name Pattern

## Question

Show the customer ID and name for customers whose names begin with the letter `A`.

## Answer

```sql
SELECT customer_id, customer_name
FROM customers
WHERE customer_name LIKE 'A%';
```
