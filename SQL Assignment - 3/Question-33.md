# Question 33 – Update Flight Status

## Question

Flights scheduled to depart from Chennai or Coimbatore have been delayed by bad weather. Change the status to `Delayed` only for those flights whose current status is `Scheduled`.

## Answer

```sql
UPDATE flights
SET status = 'Delayed'
WHERE source_city IN ('Chennai', 'Coimbatore')
  AND status = 'Scheduled';
```
