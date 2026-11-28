# Question 18 – Find Products Within a Price Range

## Question

An online store needs the names and prices of products priced between 1,000.00 and 5,000.00, including both endpoints.

## Answer

```sql
SELECT product_name, price
FROM products
WHERE price BETWEEN 1000.00 AND 5000.00;
```
