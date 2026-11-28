# Question 6 – Bank Account Management

## Question

Create a `bank_accounts` table. Each account needs an integer primary key, a required customer name, and a required unique account number. The balance is optional, and the status should default to `Active`.

## Answer

```sql
CREATE TABLE bank_accounts (
    account_id INT PRIMARY KEY,
    customer_name VARCHAR(100) NOT NULL,
    account_number VARCHAR(20) NOT NULL UNIQUE,
    balance DECIMAL(12,2),
    status VARCHAR(20) DEFAULT 'Active'
);
```
