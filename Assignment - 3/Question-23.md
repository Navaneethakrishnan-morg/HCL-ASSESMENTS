# Question 23 – Find Customers by City and Name Pattern

## Question

Display the customer ID, name, and city for customers from Chennai or Coimbatore whose names end in `a`.

## Answer

```sql
SELECT customer_id, customer_name, city
FROM customers
WHERE city IN ('Chennai', 'Coimbatore')
  AND customer_name LIKE '%a';
```
