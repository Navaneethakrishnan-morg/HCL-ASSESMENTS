# Question 14 – Bank Account Registration

## Question

Add the following rows to `bank_accounts`. The table has a default value of `Active` for `status`, so leave that column out of the insert.

| account_id | customer_name | account_number | balance |
|---:|---|---|---:|
| 401 | Suresh Kumar | ACC10001 | 25000.00 |
| 402 | Anitha Devi | ACC10002 | 45000.00 |
| 403 | Mohan Raj | ACC10003 | 18000.00 |

## Answer

```sql
INSERT INTO bank_accounts (account_id, customer_name, account_number, balance)
VALUES
    (401, 'Suresh Kumar', 'ACC10001', 25000.00),
    (402, 'Anitha Devi', 'ACC10002', 45000.00),
    (403, 'Mohan Raj', 'ACC10003', 18000.00);
```

Since `status` is omitted, MySQL applies the table's default value to each row.
