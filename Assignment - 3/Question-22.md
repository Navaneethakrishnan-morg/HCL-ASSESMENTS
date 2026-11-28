# Question 22 – Find Orders Within Amount Range

## Question

Show the order ID, customer name, and total amount for orders placed in 2025 with an amount from 2,000.00 to 10,000.00, inclusive.

## Answer

```sql
SELECT order_id, customer_name, total_amount
FROM orders
WHERE order_year = 2025
  AND total_amount BETWEEN 2000.00 AND 10000.00;
```
