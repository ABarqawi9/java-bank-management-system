# Bank Management System

A console application in Java that simulates everyday banking: log in, check a balance, deposit money and make withdrawals. I built it to practice object-oriented programming and core data structures.

## Features

- **Password-protected access** before any banking operation
- **Balance and account details** on request
- **Deposits and withdrawals,** with a check that prevents overdrawing the account
- **Transaction records** that store the type, amount, date and details of each operation

## Concepts demonstrated

| Concept | Where it's used |
| --- | --- |
| Classes and encapsulation | `Transaction` and `CustomerRequest` models |
| Lists and stacks | Storing transactions as they happen |
| Recursion | Handling repeated withdrawals |
| Queues | Structure set up for customer requests |

## Run it locally

You'll need a Java Development Kit (JDK) installed.

```bash
git clone https://github.com/ABarqawi9/java-bank-management-system.git
cd java-bank-management-system
javac BankManagementSystem.java
java BankManagementSystem
```

The demo password is set at the top of the `main` method in `BankManagementSystem.java`. After logging in, choose an option from the menu:

```
[1] View amount
[2] Deposit
[3] Withdraw Money
```

## Scope

This is a learning project. It has a single demo account, some account details are randomly generated, and data is kept in memory, so it resets when the program closes.

## Possible improvements

- Support multiple users with separate accounts
- Save accounts and transactions to a database
- Add a menu option to view transaction history
- Build a graphical interface

## Author

**Abdelrahman Barqawi** · [GitHub](https://github.com/ABarqawi9)
