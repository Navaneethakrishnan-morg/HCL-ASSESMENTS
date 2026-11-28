# Question 40 – GROUP BY and SUM

## Question

Sales are stored as individual rows in the `sales` table. Calculate the total sales amount for each product and show it with two decimal places.

## Answer

```sql
SELECT product_name,
       CAST(SUM(amount) AS DECIMAL(12,2)) AS total_sales
FROM sales
GROUP BY product_name;
```
