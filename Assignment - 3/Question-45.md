# Question 45 – FULL JOIN Equivalent in MySQL

## Question

MySQL does not provide a `FULL JOIN` keyword. Return every customer and every order, including customers with no orders and orders that reference a missing customer. Display the customer ID, customer name, order ID, and order amount.

## Answer

Use a LEFT JOIN for all customers and their matching orders, then add only the orders that had no matching customer:

```sql
SELECT c.customer_id, c.customer_name, o.order_id, o.amount
FROM customers AS c
LEFT JOIN orders AS o
    ON c.customer_id = o.customer_id

UNION ALL

SELECT c.customer_id, c.customer_name, o.order_id, o.amount
FROM orders AS o
LEFT JOIN customers AS c
    ON o.customer_id = c.customer_id
WHERE c.customer_id IS NULL;
```
