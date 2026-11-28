# Question 28 – Increase Product Price

## Question

Supplier costs have increased, so raise the price of every product in the Laptop category by 8%.

## Answer

```sql
UPDATE products
SET price = price * 1.08
WHERE category = 'Laptop';
```
