# Question 29 – Update Delivery Charges

## Question

Set the delivery charge to 75.00 for orders whose total amount is between 1,000.00 and 5,000.00, including the boundary amounts. Leave other orders unchanged.

## Answer

```sql
UPDATE orders
SET delivery_charge = 75.00
WHERE total_amount BETWEEN 1000.00 AND 5000.00;
```
