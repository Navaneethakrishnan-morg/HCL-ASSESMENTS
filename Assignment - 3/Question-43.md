# Question 43 – LEFT JOIN, COUNT and SUM

## Question

Create a summary for every customer with their order count and total amount spent. Include customers with no orders, showing zero for both totals.

## Answer

```sql
SELECT c.customer_name,
       COUNT(o.order_id) AS order_count,
       CAST(COALESCE(SUM(o.amount), 0) AS DECIMAL(12,2)) AS total_spending
FROM customers AS c
LEFT JOIN orders AS o
    ON c.customer_id = o.customer_id
GROUP BY c.customer_id, c.customer_name;
```

Counting `o.order_id` avoids counting the placeholder row produced by the LEFT JOIN for customers with no orders.
