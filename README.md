# ATM-JAVA
# Project 3: ATM Interface

A Java-based ATM system built using Object-Oriented Programming (OOP) principles — classes, objects, methods, encapsulation, and input validation.

## Goal

Develop a Java-based ATM interface that models a real-world banking system using clean object-oriented architecture.

## Files

- **`Account.java`** — represents a bank account. Balance and PIN are private (encapsulation). Handles deposit, withdraw, and balance-check logic with validation.
- **`ATM.java`** — represents the machine. Handles the menu, PIN authentication, and reading/validating user input.
- **`Main.java`** — entry point that creates a sample account and starts the session.

## How to Run

You need a Java Development Kit (JDK 8+) installed.

```bash
javac *.java
java Main
```

### Demo Login

| Field             | Value       |
|-------------------|-------------|
| Account Owner     | Alex Morgan |
| PIN               | `4521`      |
| Starting Balance  | $1500.00    |

## Features

- **Check Balance** — displays the current account balance
- **Deposit** — adds funds after validating the amount is a positive number
- **Withdraw** — subtracts funds after validating the amount is positive *and* does not exceed the current balance
- **PIN Authentication** — up to 3 attempts before the session ends
- **Input Validation** — rejects non-numeric input, negative amounts, and zero amounts with clear error messages

## Design Overview

### `Account`
Models a customer's account. All fields (`balance`, `pin`, etc.) are `private`, enforcing **encapsulation** — no other class can directly modify account data. Instead, controlled methods are exposed:

- `deposit(double amount)`
- `withdraw(double amount)`
- `checkBalance()`
- `checkPin(String enteredPin)`
- `changePin(String newPin)`

Each method validates its own inputs before mutating state, so the account can never end up in an invalid state (e.g., negative balance).

### `ATM`
Models the machine itself. It does **not** store or manipulate balances directly — it holds a reference to an `Account` and delegates all financial logic to it. Responsibilities:

- Displaying the menu
- Reading and validating raw user input (numbers, menu choices)
- Handling PIN authentication with a limited number of attempts
- Routing valid requests to the appropriate `Account` method

### `Main`
The entry point. Creates one sample `Account`, wires it into an `ATM`, and starts the session.

## Key OOP Concepts Demonstrated

- **Classes & Objects** — `Account` and `ATM` are distinct, purposeful classes
- **Encapsulation** — private fields with controlled public methods
- **Separation of Concerns** — ATM handles interaction, Account handles business logic
- **Input Validation** — guards against invalid amounts, non-numeric input, and insufficient funds

## Possible Extensions

- Support multiple accounts via a `Bank` class holding a list of `Account` objects
- Add a transaction history log (list of deposits/withdrawals with timestamps)
- Persist account data to a file or database between sessions
- Add a "Change PIN" menu option (the method already exists in `Account`)
