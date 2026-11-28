# Question 4 – Online Product Catalog

## Question

Create a `products` table with a unique product ID, mandatory product name, category, and price. The ID is the primary key and `product_name` cannot be `NULL`. Use `INT`, `VARCHAR(100)`, `VARCHAR(50)`, and `DECIMAL(10,2)`.

## Answer

```sql
CREATE TABLE products (
    product_id INT PRIMARY KEY,
    product_name VARCHAR(100) NOT NULL,
    category VARCHAR(50),
    price DECIMAL(10,2)
);
```
