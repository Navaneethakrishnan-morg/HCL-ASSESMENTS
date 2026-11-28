# Question 5 – Library Member Registration

## Question

Create a `library_members` table with an integer primary key, a required member name, and a required unique email address. A phone number is optional. Use `VARCHAR(100)` for the name, `VARCHAR(150)` for email, and `VARCHAR(15)` for phone.

## Answer

```sql
CREATE TABLE library_members (
    member_id INT PRIMARY KEY,
    member_name VARCHAR(100) NOT NULL,
    email VARCHAR(150) NOT NULL UNIQUE,
    phone VARCHAR(15)
);
```
