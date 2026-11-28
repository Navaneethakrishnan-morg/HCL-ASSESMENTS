# Question 30 – Upgrade Customer Membership

## Question

Upgrade customers who have spent at least 75,000.00 to Gold membership and set their discount to 15.00.

## Answer

```sql
UPDATE customers
SET membership = 'Gold',
    discount = 15.00
WHERE total_spent >= 75000.00;
```
