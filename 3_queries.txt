-- Query 1) List each the loan payment (loan_no, payment_no, amount, method) that was paid
#           on time and the payment was more than $15, order the result by loan_no in
#			ascending order. (the status of the payment is “On time”)

SELECT l.loan_no, p.payment_no, p.amount, p.method
FROM Loan as l
LEFT JOIN Payment as p
	ON l.loan_no = p.loan_no
WHERE p.status = 'On time'
	AND p.amount >= 15
ORDER BY l.loan_no ASC;


--  Query 2) List all the customers (ssn, first name, last name) who have at least one account
#			 with balance more than $10000. Don’t list a customer twice if he/she has more
#		 	 than one account satisfy the condition.

SELECT DISTINCT c.ssn, c.fname, c.lname
FROM Customer as c
JOIN Owns as o
	ON c.ssn = o.ssn
JOIN Account as a
	ON o.acc_no = a.acc_no
WHERE a.balance > 10000;

-- Query 3) List all customers (ssn, first name, last name) who own more than 2 accounts. If
#			an account is shared, you should also count it in.

SELECT c.ssn, c.fname, c.lname
FROM Customer as c
LEFT JOIN Owns as o
	ON c.ssn = o.ssn
GROUP BY c.ssn, c.fname, c.lname
HAVING COUNT(*) > 2;

-- Query 4) List all the customers (ssn, first name, last name, phone number) who own
#			account ‘000000001’

SELECT c.ssn, c.fname, c.lname, c.phone
FROM Customer as c
LEFT JOIN Owns as o
	ON c.ssn = o.ssn
WHERE o.acc_no = '000000001';

-- Query 5) List each the loan payment (payment number, due date) of “John Smith” that has
#			been paid by check.

SELECT p.payment_no, p.due_date
FROM Customer as c
LEFT JOIN Borrows as b
	ON c.ssn = b.ssn
LEFT JOIN Payment as p
	ON b.loan_no = p.loan_no
WHERE c.fname = 'John'
	AND c.lname = 'Smith'
    AND p.method = 'Check';

-- Query 6) List each the customer (ssn, first name, last name) who has at least one loan. List
#			a customer only once.

SELECT DISTINCT c.ssn, c.fname, c.lname 
FROM Customer as c
JOIN Borrows as b
	ON c.ssn = b.ssn;
    
-- Query 7) Retrieve all the loans that “John Smith” has. If a loan is shared by him and other
#			customers, you should count it in. Please list John’s ssn and number of loans he
#			has.

SELECT ssn, COUNT(*) AS loan_count
FROM Borrows
WHERE ssn = '929385735'
GROUP BY ssn;

-- Query 8) Retrieve the total account balance of a customer if a customer has more than 2
#			accounts. If an account is shared, you should also count it in. List ssn, number of
#			accounts, and total balance.

SELECT c.ssn, COUNT(*) AS total_accounts, SUM(a.balance) AS balance_sum
FROM Customer as c
JOIN Owns as o
	ON c.ssn = o.ssn
JOIN Account as a
	ON o.acc_no = a.acc_no
GROUP BY c.ssn
HAVING COUNT(*) > 2;

-- Query 9)	List each customer with his/her favorite branch (customer SSN, Customer Last
#			Name, Branch Name, Branch address). If a customer does not have a favorite
#			branch, then the branch name and branch address should be NULL.

SELECT c.ssn, c.lname, b.name, b.address
FROM Customer as c
LEFT JOIN Branch as b
	ON c.fv_branch = b.name;
    
-- Query 10)  For each customer who has a favorite branch, list the customer SSN, customer last
# 			  name, and the name of his/her favorite branch.

SELECT ssn, lname, fv_branch
FROM Customer
WHERE fv_branch IS NOT NULL;

-- Query 11) Retrieve the highest fee among all accounts.

SELECT MAX(fee) as highest_fee
FROM Account;

-- Query 12) Retrieve the loan that has the highest interest rate among all loans. List the loan
#			 number, type, and the interest rate. If there is a tie of highest interest rate, list all
#			 loans with the highest interest rate.

SELECT loan_no, ltype, interest_rate
FROM Loan
WHERE interest_rate =
	(SELECT MAX(interest_rate)
	 FROM Loan);

