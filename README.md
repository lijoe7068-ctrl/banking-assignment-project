# banking-assignment-project

# Banking Management Relational Database

A relational database designed in MySQL to manage banking operations, including customers, accounts, loans, and payments.

## Schema Design (3NF)
The database consists of 7 tables designed to handle many-to-many relationships (e.g., customers sharing accounts or loans) using junction tables (`Owns`, `Borrows`).
- **Branch:** Stores branch names and addresses.
- **Customer:** Stores customer info and their favorite branch.
- **Account:** Stores account balances and fees (enforces `balance >= 0`).
- **Owns:** Junction table linking Customers to Accounts.
- **Loan:** Stores loan amounts and interest rates.
- **Borrows:** Junction table linking Customers to Loans.
- **Payment:** Tracks payments made towards loans.

## Key Constraints & Features
- **Data Integrity:** Used `CHECK` constraints to ensure balances and loan amounts cannot go negative.
- **Referential Integrity:** Used `FOREIGN KEY` constraints with `ON DELETE CASCADE` to prevent orphaned records (e.g., if a loan is deleted, its payments are automatically removed).

## Example Query & Output

**Query:** Find the total account balance for customers who have more than 2 accounts.
```sql
SELECT c.ssn, COUNT(*) AS total_accounts, SUM(a.balance) AS balance_sum
FROM Customer as c
JOIN Owns as o ON c.ssn = o.ssn
JOIN Account as a ON o.acc_no = a.acc_no
GROUP BY c.ssn
HAVING COUNT(*) > 2;

**Output:**

| ssn | total_accounts | balance_sum |
| :--- | :--- | :--- |
| 929385735 | 3 | 22500.00 |
