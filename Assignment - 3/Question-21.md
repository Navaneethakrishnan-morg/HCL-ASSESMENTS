# Question 21 – Find Products by Category and Name Pattern

## Question

Display the product name, category, and price for products in the Laptop or Mobile category whose names contain `Pro`.

## Answer

```sql
SELECT product_name, category, price
FROM products
WHERE category IN ('Laptop', 'Mobile')
  AND product_name LIKE '%Pro%';
```
