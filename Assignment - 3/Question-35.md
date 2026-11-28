# Question 35 – Update Product Stock and Status

## Question

For products in Electronics or Accessories with fewer than 10 units in stock, add 20 units and set the status to `In Stock`.

## Answer

```sql
UPDATE inventory
SET stock_quantity = stock_quantity + 20,
    status = 'In Stock'
WHERE category IN ('Electronics', 'Accessories')
  AND stock_quantity < 10;
```
