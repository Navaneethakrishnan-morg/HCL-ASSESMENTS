# Question 31 – Update Library Book Availability

## Question

Set `available_copies` to 5 for every book in either the Programming or Database category.

## Answer

```sql
UPDATE books
SET available_copies = 5
WHERE category IN ('Programming', 'Database');
```
