# Question 25 – Find Suitable Products for a Promotion

## Question

Return the product ID, name, category, and price of products in Electronics, Accessories, or Computer, priced between 2,000.00 and 50,000.00 inclusive, whose names start with `Smart` or `Pro`.

## Answer

```sql
SELECT product_id, product_name, category, price
FROM products
WHERE category IN ('Electronics', 'Accessories', 'Computer')
  AND price BETWEEN 2000.00 AND 50000.00
  AND (product_name LIKE 'Smart%' OR product_name LIKE 'Pro%');
```
