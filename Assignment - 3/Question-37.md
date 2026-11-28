# Question 37 – LEFT JOIN

## Question

Show every customer and their order ID, including customers with no orders. The `customers` and `orders` tables are related by `customer_id`.

## Answer

```sql
SELECT c.customer_name, o.order_id
FROM customers AS c
LEFT JOIN orders AS o
    ON c.customer_id = o.customer_id;
```

For a customer without an order, the `order_id` result is `NULL`.
