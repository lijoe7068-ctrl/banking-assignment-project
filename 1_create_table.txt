CREATE TABLE Branch (
	name VARCHAR(25) NOT NULL,
    address VARCHAR(50),
    
    CONSTRAINT branchpk
    PRIMARY KEY(name)
);

CREATE TABLE Customer (
	ssn CHAR(9) NOT NULL,
    fname VARCHAR(25) NOT NULL,
    lname VARCHAR(25) NOT NULL,
    phone CHAR(10),
    address VARCHAR(50),
    fv_branch VARCHAR(25),
    
    CONSTRAINT customerpk
    PRIMARY KEY(ssn),
    
    CONSTRAINT fvbranchfk
    FOREIGN KEY(fv_branch) REFERENCES Branch(name)
    ON DELETE SET NULL
    ON UPDATE CASCADE
);

CREATE TABLE Account (
	acc_no CHAR(9) NOT NULL,
    balance DECIMAL(15,2) NOT NULL DEFAULT 0.00 CHECK (balance >= 0),
    atype VARCHAR(10) NOT NULL,
    fee DECIMAL(7,2) NOT NULL DEFAULT 0.00 CHECK (fee >= 0),
    
    CONSTRAINT accountpk
    PRIMARY KEY(acc_no)
);

CREATE TABLE Owns (
	ssn CHAR(9) NOT NULL,
    acc_no CHAR(9) NOT NULL,
    own_date DATE,
    
    CONSTRAINT ownspk
    PRIMARY KEY (ssn, acc_no),
    
    CONSTRAINT ssnfk_own
    FOREIGN KEY(ssn) REFERENCES Customer(ssn)
    ON DELETE CASCADE
	ON UPDATE RESTRICT,
    
    CONSTRAINT accfk_own
    FOREIGN KEY(acc_no) REFERENCES Account(acc_no)
    ON DELETE CASCADE
    ON UPDATE CASCADE
);

CREATE TABLE Loan (
	loan_no CHAR(9) NOT NULL,
    amount DECIMAL(15,2) NOT NULL DEFAULT 0.00 CHECK (amount >= 0),
    ltype VARCHAR(10),
    interest_rate DECIMAL(7,4) NOT NULL DEFAULT 0.00 CHECK (interest_rate >= 0),
    
    CONSTRAINT loanpk
    PRIMARY KEY(loan_no)
);

CREATE TABLE Borrows (
	ssn CHAR(9) NOT NULL,
    loan_no CHAR(9) NOT NULL,
    
    CONSTRAINT borrowpk
    PRIMARY KEY(ssn,loan_no),
    
    CONSTRAINT customerfk_borrow
    FOREIGN KEY(ssn) REFERENCES Customer(ssn)
    ON DELETE CASCADE
    ON UPDATE RESTRICT,
    
    CONSTRAINT loanfk_borrow
    FOREIGN KEY(loan_no) REFERENCES Loan(loan_no)
    ON DELETE CASCADE
    ON UPDATE CASCADE
);

CREATE TABLE Payment (
	loan_no CHAR(9) NOT NULL,
    payment_no CHAR(4) NOT NULL,
    amount DECIMAL(10,2) NOT NULL CHECK (amount >= 0),
    method VARCHAR(10),
    status VARCHAR(10) NOT NULL,
    due_date DATE,
    
    CONSTRAINT paymentpk
    PRIMARY KEY(loan_no, payment_no),
    
    CONSTRAINT loanfk_payment
    FOREIGN KEY(loan_no) REFERENCES Loan(loan_no)
    ON DELETE CASCADE
    ON UPDATE CASCADE
);
